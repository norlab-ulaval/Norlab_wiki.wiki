Now that we installed ROS2, it can be complicated to process ROS1 bags

## Convert to ROS2 bags

```sh
pip3.10 install rosbags

rosbags-convert foo.bag --dst /path/to/bar

rosbags-convert foo.bag --dst ./imudata-rosbag --include-topic /imu/data --include-topic /imu/data_raw
```

## Use old melodic methods

If you need to use melodic to process old ROS1 data, you can use Docker :

```console
$ docker run -v /path/to/data/directory:/mnt/mydata -it ros:melodic
```

Your data will be inside `/mnt/mydata` in the container



