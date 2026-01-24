# High-Resolution Motion Capture (HRMC) Dataset
<p align="center">
    <img width="600px" src="https://github.com/user-attachments/assets/b6524aae-2229-4826-9e66-2cfc4953dc1b"/>
</p>

## Download link
The dataset is available for download <a href="http://norlab.s3.valeria.science/deschenes2026_dataset/HRMC.zip?AWSAccessKeyId=FOSIRHLLSYU1ZZU5GKBS&Expires=2374037395&Signature=dqgFhMcHDTh7noQjqV8rVcH3kTw%3D">here</a>.

## Calibration
The extrinsic calibration between the lidar and IMU can be published as TFs in ROS 2 Humble using the following launch file:
```
<launch>
    <node pkg="tf2_ros" exec="static_transform_publisher" name="xsens_tf_pub" args="--x 0 --y 0 --z 0 --yaw 0 --pitch 0 --roll 0 --frame-id base_link --child-frame-id mti30"/>
    <node pkg="tf2_ros" exec="static_transform_publisher" name="vectornav_tf_pub" args="--x -0.074 --y 0.065 --z -0.0086 --yaw 0.785398163 --pitch 0 --roll 0 --frame-id mti30 --child-frame-id vn100"/>
    <node pkg="tf2_ros" exec="static_transform_publisher" name="lidar_tf_pub" args="--x 0.014 --y 0.081 --z 0.0262 --yaw 2.007 --pitch 0 --roll 0 --frame-id mti30 --child-frame-id rslidar16"/>
</launch>
```
