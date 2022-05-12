This page is dedicated to sharing our dataset for our paper entitled "Kilometer-scale autonomous navigation in subarctic forests: challenges and lessons learned", available [here](https://arxiv.org/abs/2111.13981). The dataset consists of a ".bag" file for every run documented in the paper.

<p align="center">
  <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Datasets/fr2021/warthog_fr2021.jpg" />
</p>

# Fetching the data

You can start downloading the data by clicking on this [link](http://norlab.s3.valeria.science/fr2021_dataset/winter_dataset.zip/winter.zip?AWSAccessKeyId=5V3YMT506FUVIZE75QOB&Expires=1674738102&Signature=FbrD3017RAJkhZrPnnYCPRb1%2F3Q%3D).
The download size is 128GB and the uncompressed data is 245GB.

Two versions of the dataset are present. "with_mapping" includes the localization mapping that was computed realtime and "no_mapping" includes the same data, with mapping filtered out.

# Running the data

In order to save space, we have only recorded the lidar packets, and not the full scans. Thus, the lidar driver is required to re-compute the lidar point clouds in post-processing. Please follow the following steps:

* Add the [Robosense lidar drivers](https://github.com/norlab-ulaval/ros_rslidar) in your catkin workspace;
* Add our [Norlab Rosbag play package](https://github.com/norlab-ulaval/norlab_bag_player) to your catkin workspace;

Then use the following command:

```
roslaunch norlab_bag_player warthog.launch bagfile:="<PATH_TO_BAG>"
```

You can also use the "rate" and "start" arguments to adjust playback rate and start time.