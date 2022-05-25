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
