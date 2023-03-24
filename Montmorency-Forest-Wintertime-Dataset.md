This page is dedicated to sharing our dataset for our paper entitled ["Kilometer-scale autonomous navigation in subarctic forests: challenges and lessons learned"](https://fieldrobotics.net/Field_Robotics/Volume_2_files/Vol2_50.pdf). 
The dataset consists of a `.bag` file for every run documented in the paper.

<p align="center">
  <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Datasets/fr2021/warthog_fr2021.jpg" />
</p>

# Fetching the data

:point_right: [Download data here](http://norlab.s3.valeria.science/fr2021_dataset/winter_dataset.zip/winter.zip?AWSAccessKeyId=5V3YMT506FUVIZE75QOB&Expires=2284487825&Signature=2dK7%2Fxexz1ntul%2BQ6OADFQ96G6o%3D) (zip file of 128 GB) 

Two versions of the dataset are present. "with_mapping" includes the localization mapping that was computed in real time and "no_mapping" includes the same data, with mapping filtered out. Table 2 in the Field Report paper documents all runs.

We have also added the data for runs that have been conducted in the month of October. The following link can be used to access the data for these runs.

:point_right: [Download october data here](http://norlab.s3.valeria.science/fr2021_dataset/fr2021_dataset/october_dataset/october_nomap.zip?AWSAccessKeyId=5V3YMT506FUVIZE75QOB&Expires=2284487995&Signature=ojOAYhwZzKNfqV7eJ%2BIjaOX2M6Q%3D) (zip file of 22 GB) 

The following table documents the runs for the latter october dataset

| Run ID       | Path      | Start POI  | End POI    | Success    |
|--------------|-----------|------------|------------|------------|
| 1            | A         | Garage     | Cabin      |:heavy_check_mark:|
| 2            | B         | Cabin      | Garage     |:x:|
| 3            | C         | Garage     | Garage     |:heavy_check_mark:|

# Running the data

In order to save space, we have only recorded the lidar packets and not the full scans. Thus, the lidar driver is required to re-compute the lidar point clouds in post-processing. Please follow the following steps:

* Add the [Robosense lidar drivers](https://github.com/norlab-ulaval/ros_rslidar) in your catkin workspace;
* Add our [Norlab Rosbag play package](https://github.com/norlab-ulaval/norlab_bag_player) to your catkin workspace;

Then use the following command:

```
roslaunch norlab_bag_player warthog.launch bagfile:="<PATH_TO_BAG>"
```

You can also use the "rate" and "start" arguments to adjust the playback rate and start time.