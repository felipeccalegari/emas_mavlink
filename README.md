# Embedded-MAS MAVLink extension
`emas_mavlink` extends [Embedded-MAS](https://github.com/embedded-mas/embedded-mas) so [Jason](https://github.com/jason-lang/jason) BDI agents can exchange MAVLink messages with an autopilot over a serial connection. The bundled JaCaMo example uses PX4 software-in-the-loop (SITL) with Gazebo. The MAVLink bridge runs without ROS or MAVROS.

[Read the project wiki for architecture, setup, and agent examples](https://github.com/felipeccalegari/emas_mavlink/wiki)

## How it works

- **Connection.** `Mavlink4EmbeddedMas` opens the serial port, starts a background receiver, sends periodic ground-control-station heartbeats, and requests telemetry streams. It uses DroneFleet 1.1.11 to encode outgoing MAVLink 2 packets and decode incoming messages.
- **Actions.** The agent's YAML maps a Jason action name (`actionName`) to a MAVLink command or operation (`actuationName`). The example's Gradle build generates the corresponding Jason internal actions. The bridge encodes their arguments for transmission and handles multi-step operations such as mission upload. It also supports local position setpoints and parameter reads and writes.
- **Perceptions.** The bridge converts decoded telemetry into JSON, which the Embedded-MAS monitor turns into Jason perceptions. The device keeps the latest pending update per perception name and asks Jason to resume sensing when data arrive. Agent plans can use these perceptions as beliefs or react to belief changes. Common examples include `heartbeat(...)`, `localpositionned(...)`, `battery(...)`, and `nav_pose_local(...)`.

## Try it in simulation

### Existing local PX4 and Gazebo installation

Use JDK 21 and install `socat`. For a local PX4 1.16.x SITL setup, start the virtual serial bridge in one terminal and leave it running.

```sh
sudo socat -d -d pty,raw,echo=0,link=/dev/ttyV1,wait-slave,user="$(id -un)",mode=660 udp:127.0.0.1:14560,sourceport=14561
```

In a second terminal, run `make px4_sitl gz_x500` from the PX4-Autopilot checkout. Once PX4 is ready, run this command in the **PX4 shell** to add the matching UDP endpoint.

```text
mavlink start -u 14560 -o 14561 -t 127.0.0.1 -m onboard -r 40000
```

In a third terminal, clone this repository and enter it.

```sh
git clone https://github.com/felipeccalegari/emas_mavlink.git
cd emas_mavlink
```

### Docker

The companion [PX4, Gazebo, and MAVROS 2 Docker environment](https://github.com/felipeccalegari/mavros2_px4_docker) clones this repository into `/root/Agents/Mavlink` on container startup when that directory is empty. It also configures the PX4 MAVLink endpoint and the virtual serial port at `/dev/ttyV1`.

Follow the companion README to build and start the container and launch the PX4 `gz_x500` simulation. Once PX4 is ready, open a second terminal on the host and enter the container.

```sh
docker exec -it px4_ros2 bash
cd /root/Agents/Mavlink
```

Continue with **Build and run the agent** below.

### Build and run the agent

From the root of `emas_mavlink`, publish the extension to your local Maven repository. The example resolves `embedded-mas:embedded-mas:0.061-SNAPSHOT` from there. Run both wrappers as the same user and repeat the publication step after changing the bridge Java code. The first build needs internet access to fetch Gradle and dependencies.

```sh
./gradlew publishToMavenLocal
cd examples/jacamo/serial_device/perception_action
```

For a telemetry-only test, comment out the initial goal `!reposition.` in `src/agt/sample_agent.asl` and add this plan.

```asl
+heartbeat(_,_,_,_,_,_) <-
    .print("Received a MAVLink heartbeat.").
```

```sh
./gradlew run
```

The heartbeat message in the JaCaMo console confirms that PX4 telemetry reached a Jason plan. To exercise actions and perceptions together in SITL, restore the original goal and relaunch the agent. The bundled scenario takes off, advances through a series of altitude targets based on local-position telemetry, and lands. To try a different scenario, enable its goal and plan in `sample_agent.asl` and disable the current initial goal.

If no telemetry arrives, check that `socat` is running, that PX4 has the matching MAVLink endpoint, and that the agent process can open the serial port configured in `src/agt/sample_agent.yaml`.

## Where to make changes

- [`perception_action.jcm`](examples/jacamo/serial_device/perception_action/perception_action.jcm) selects which agent to launch and which agent architecture to use.
- [`sample_agent.asl`](examples/jacamo/serial_device/perception_action/src/agt/sample_agent.asl) contains agent goals, plans, and sample perception handlers.
- [`sample_agent.yaml`](examples/jacamo/serial_device/perception_action/src/agt/sample_agent.yaml) configures the serial port, baud rate, and action mappings.
- [`Mavlink4EmbeddedMas.java`](src/main/java/embedded/mas/bridges/javard/Mavlink4EmbeddedMas.java) implements the protocol bridge.


## Examples



**Actions** tested:

| Action | Jason internal action | MAVLink parameters |
|---|---|---|
| Arming | `.arming(1)` | `1`: arm; `21196`: force arm |
| Set Mode* | `.set_mode(1,6,0)` | `1`: custom; `6`: PX4 Offboard; `0`: no submode |
| Takeoff | `.takeoff(0,0,0,0,Lat,Lon,Alt)` | param1, param2, param3, yaw, latitude, longitude, altitude |
| Land | `.land(0,0,0,0,Lat,Lon,Alt)` | abort altitude, precision land mode, unused param, yaw, latitude, longitude, altitude |
| Return to Launch | `.rtl` | No parameters |
| Reposition | `.reposition(-1,1,0,0,Lat,Lon,Alt)` | ground speed, bitmask, reserved, yaw, latitude, longitude, altitude |
| Mission Clear | `.mission_clear` | No parameters (clears local mission buffer)|
| Mission Upload/Item | `.mission_item(Lat,Lon,Alt)` | latitude, longitude, altitude (adds an item to that buffer)|
| Mission Start | `.mission_start(0,-1)` | first item, last item (uploads the buffered mission and requests to start. -1 is the last buffered item) |
| Local setpoint | `.sp_local(Forward,Right,Up)` | body-relative forward, right, up in meters |
| Parameter Set | `.param_set("MPC_Z_VEL_MAX_UP",Value)` | parameter name, value |

* *A list of custom modes for PX4 can be found in the [PX4 repository](https://github.com/PX4/PX4-Autopilot/blob/main/src/modules/commander/px4_custom_mode.h) or in the [forum](https://discuss.px4.io/t/mav-cmd-do-set-mode-all-possible-modes/8495/7).

- The extension works with multiple commands that uses _MAV_CMD_*_ dialects from MAVLink _common.xml_ as long as they're present in the MavCmd enum from DroneFleet.

- Waypoints are set up via Missions (internal action "_.mission_item_") only using Lat (Degrees), Lon (Degrees) and Alt (Meters) parameters, which by default uses its own standards but the Mavlink4EmbeddedMas class will automatically multiply the Lat and Lon coordinates by multiplier so Agent Programmer only needs to insert normal degrees (eg. 45.273333) instead of a large number. Also the code uploads mission items as *MISSION_ITEM_INT*, where a *Takeoff* is the first item, and the rest are considered _Waypoints_.

- Adding new agent actions: in the sample_agent.yaml, user can add "*actionName*", which will be the action used in the .asl file and the respective Mavlink code in "*actuationName*".

### Perceptions summary:
Incoming MAVLink telemetry is also converted automatically into Jason perceptions. The perception name is derived from the MAVLink message type by removing `_`, joining the words, and converting the result to lowercase. For example, `GLOBAL_POSITION_INT` becomes `globalpositionint(...)` and `LOCAL_POSITION_NED` becomes `localpositionned(...)`. To discover the exact argument order for a perception, the easiest approach is to temporarily add a debug plan in the `.asl` file with variables for all arguments, print them, and then refine the final perception handler with only the fields you need.



| Perception | MAVLink syntax - Jason Perception| MAVLink parameters |
|---|---|---|
| State / heartbeat | `heartbeat(Type,Autopilot,BaseMode,CustomMode,SystemStatus,Version)` | vehicle type, autopilot type, base mode, custom mode, system status, MAVLink version |
| Local position | `localpositionned(_,X,Y,Zned,Vx,Vy,Vz)` | `X,Y,Zned`: local NED position; `Vx,Vy,Vz`: local NED velocity |
| Attitude / IMU | `attitude(_,Roll,Pitch,Yaw,_,_,_,)` | `Roll`: roll; `Pitch`: pitch; `Yaw`: yaw; remaining fields ignored |
| Battery | `battery(PNorm,PRaw,VoltageV,CurrentA)` | `PNorm`: normalized percentage; `PRaw`: raw percentage; `VoltageV`: voltage; `CurrentA`: current |
| System status | `sysstatus(...,BatteryRemaining,...)` | `BatteryRemaining`: battery percentage; other fields ignored |
| Status text | `statustext(Severity,Text,_,_)` | `Severity`: message severity; `Text`: PX4/autopilot message; remaining fields ignored |
| Global position | `globalpositionint(_,Lat,Lon,Alt,RelAlt,_,_,_,_)` | `Lat`: latitude; `Lon`: longitude; `Alt`: altitude; `RelAlt`: relative altitude |
| Relative altitude | Included in `globalpositionint(...,RelAlt,...)` | `RelAlt`: relative altitude |
| Parameter update | `paramvalue(ID,Value,Type,Count,Index)` | `ID`: parameter name; `Value`: value; `Type`: type; `Count`: total count; `Index`: parameter index |
| Navigation pose | `nav_pose_local(X,Y,Z,Yaw)` | `X,Y,Z`: local position; `Yaw`: heading |


## Current limitations

- **Fixed parameters.** The bridge uses fixed MAVLink source IDs `255/190` and default target IDs `1/1`. These defaults fit the single-vehicle example.
- **DroneFleet dependencies.** Generic perception names and positional arguments come from DroneFleet payload classes. Verify field order, units, and handling of missing values before using a perception in a plan.
- **Acknowledgement handling.** The bridge exposes incoming acknowledgements as `command_ack(Command,Result,Stamp,SourceSystem,SourceComponent)`. Command transmission and acknowledgement are asynchronous. Rapid acknowledgements can overwrite one another before the agent reads them, and the bridge does not correlate each acknowledgement with an action call. Use telemetry to verify the expected vehicle state change.
- **System modularity.** `Mavlink4EmbeddedMas` handles serial communication, MAVLink message processing, perception generation, and higher-level operations such as mission upload and local setpoints. YAML can map agent actions to supported MAVLink operations. Adding a new operation that needs custom handling requires changing the bridge class, which makes that logic harder to test and reuse independently.