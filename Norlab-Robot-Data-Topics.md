Note : This list of topics may vary depending on when the data was/is taken

## Warthog

| Data              | Topic                                           | Frequency (Hz) | Notes                  |
| ----------------- | ----------------------------------------------- | -------------- | ---------------------- |
| **Electrical**    |                                                 |                |                        |
| MCU global data   | `/mcu/status`                                   | 1              |                        |
| Left drive        | `/left_drive/status/battery_{current,voltage}`  | 1              |                        |
| Right drive       | `/right_drive/status/battery_{current,voltage}` | 1              |                        |
| **Speeds**        |                                                 |                |                        |
| Control speed     | `/cmd_vel`                                      |                |                        |
| Encoders speed    |                                                 |                |                        |
| Left drive speed  | `/left_drive/status/speed`                      | 4              |                        |
| Right drive speed | `/right_drive/status/speed`                     | 4              |                        |
| **Odometry**      |                                                 |                |                        |
| ICP odometry      | `/icp_odom`                                     |                |                        |
| IMU odometry      | `/imu_and_wheel_odom`                           | 100            | no twist               |
| GPS odometry      | Postprocessed data from REACHRS                 | 5              |                        |
| Warthog odometry  | `/warthog_velocity_controller_odom`             | 20             | no twist               |
| **Inertial**      |                                                 |                |                        |
| IMU data          | `/MTI_imu/data`                                 |                |                        |
| Warthog IMU       | `/imu/data`                                     | 35             | noisy imu, upside down |
| **GPS**           |                                                 |                |                        |
| GPS message       | `/gps/*`                                        |                |                        |

```mermaid
graph LR

    commanded([<strong>Commanded<br/>velocities</strong><pre>/vel_cmd</pre>])
    commanded --> cmdvel([<pre>/cmd_vel</pre>])
    commanded --> rcteleopcmd([<pre>/rc_teleop/cmd_vel</pre>])
    commanded --> warthogcmd([<pre>/warthog_velocity_controller/cmd_vel</pre>])

    odometry([<strong>Odometry</strong></br><pre>/odom</pre>])
    odometry --> icpodom([<pre>/icp_odom</pre>])
    odometry --> imuodom([<pre>/imu_and_wheel_odom</pre>])

    imu([<strong>IMU</strong></br><pre>/imu_data</pre>])
    imu --> imudata([<pre>/MTI_imu/data</pre>])

    wheels([<strong>Wheel</br>velocities</strong></br><pre>/wL, /wR, /velL, /velR</pre>])
    wheels --> wL([Angular speed ω - L<pre>/left_drive/status/speed</pre>])
    wheels --> wR([Angular speed ω - R<pre>/right_drive/status/speed</pre>])
    wheels --> vL([Speed - L<pre>/left_drive/velocity</pre>])
    wheels --> vR([Speed - R<pre>/right_drive/velocity</pre>])

    elecmot([<strong>Motor</br>electrical</strong></br><pre>/voltL, /voltR, /IL, /IR</pre>])
    elecmot --> voltL([Voltage - L<pre>/left_drive/status/battery_voltage</pre>])
    elecmot --> voltR([Voltage - R<pre>/right_drive/status/battery_voltage</pre>])
    elecmot --> ampL([Current - L<pre>/left_drive/status/battery_current</pre>])
    elecmot --> ampR([Current - R<pre>/right_drive/status/battery_current</pre>])

```





