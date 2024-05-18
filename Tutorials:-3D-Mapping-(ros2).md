This tutorial is an update of a [3D Mapping tutorial](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Tutorials%3A-3D-Mapping-%28ros1%29), created by [Simon-Pierre Deschênes](https://norlab.ulaval.ca/people/sp_deschenes/) (Thanks :tada:).

# Preparation

This guide assumes that you have basic knowledge of ROS 2. If it is not the case, or you don't have ROS 2 installed, please visit the official ROS 2 tutorials first: <https://docs.ros.org/en/humble/index.html>

## Copying the demonstration data

Copy the content from the Google Drive [link](https://drive.google.com/file/d/1fUM0UA_ebmoAjiMG042i71cXWhKkQnfA/view?usp=sharing) in a folder named demo/ in your home folder.
Or download using:

```sh
cd ~/
wget -O demo.zip "http://norlab.s3.valeria.science/demo.zip?AWSAccessKeyId=XMBLP3A0338XN5LASKV2&Expires=2290342833&Signature=NXn1f%2BeJ7NptrzUkNzHtEvdicjc%3D"
unzip demo.zip
rm demo.zip
```

## Installing libnabo

```sh
cd ~/
mkdir repos && cd repos/
git clone https://github.com/ethz-asl/libnabo.git
cd libnabo/
mkdir build && cd build/
cmake -DCMAKE_BUILD_TYPE=Release ..
make
sudo make install
```

N.B.: By default, parallel compilation is disabled. You can add the `-j` option followed by a number after the `make` command to set the maximum number of parallel jobs and to allow a faster compilation. If you put nothing after `-j` , there will be no limit to the number of jobs.

## Installing libpointmatcher

```sh
cd ~/repos/
git clone https://github.com/ethz-asl/libpointmatcher.git
cd libpointmatcher/
mkdir build && cd build/
cmake -DCMAKE_BUILD_TYPE=Release ..
make
sudo make install
```

## Installing norlab_icp_mapper

```sh
cd ~/repos/
git clone https://github.com/norlab-ulaval/norlab_icp_mapper.git
cd norlab_icp_mapper/
mkdir build && cd build/
cmake -DCMAKE_BUILD_TYPE=Release ..
make
sudo make install
```

## Fetching libpointmatcher_ros

```sh
cd ~/
mkdir -p ros2_ws/src && cd ros2_ws/src/
git clone https://github.com/norlab-ulaval/libpointmatcher_ros.git
```

## Fetching norlab_icp_mapper_ros

```sh
cd ~/ros2_ws/src/
git clone https://github.com/norlab-ulaval/norlab_icp_mapper_ros.git
```

## Fetching mapper_config_template

```sh
cd ~/ros2_ws/src/
git clone https://github.com/norlab-ulaval/mapper_config_template.git
```

## Compiling ros workspace

```sh
cd ~/ros2_ws/
colcon build --symlink-install
source ~/ros2_ws/install/setup.bash
```

# Mapping basics

## Behind the scenes

Behind the scenes, the mapper node takes a lidar point cloud, registers it in the
existing map using libpointmatcher and add it at the right place in the map. All of
this is done while keeping track of the pose of the robot. During this process, some
filters are applied on point clouds before and after map updates. Furthermore, between
map updates (slow), the mapper continuously localizes the robot in the map (fast) to
ensure good localization at all times.

## Mapper configuration files

The mapper configuration template contains four important files :

* params/icp_config.yaml : This file contains the ICP parameters used by
libpointmatcher to do the registration of new point clouds in the map.
* params/input_filters_config.yaml : This file contains the list of filters which
are applied to the new point clouds before being processed.
* params/map_post_filters_config.yaml : This file contains the list of filters
which are applied to the map after adding the new point cloud.
* launch/mapper.launch : This file contains general mapping parameters (e.g. map
density, map update conditions, etc.)

<p align="center">
   <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/3D_mapping/images/mapper_flowchart.png" alt="drawing" height="450"/>
</p>

## Running the demo

```sh
ros2 launch mapper_config_template mapper.launch
rviz2 -d ~/demo/config.rviz
ros2 bag play ~/demo/demo --clock
```

<p align="center">
   <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/3D_mapping/images/trajectory.png" alt="drawing" width="900" height="600"/>
</p>

# Adjusting mapping parameters

## Lowering the map density

Open the file `~/ros2_ws/src/mapper_config_template/launch/mapper.launch` and change
the following parameter:
`min_dist_new_point : 0.03 -> 0.1`

## Changing the map update condition

Open the file `~/ros2_ws/src/mapper_config_template/launch/mapper.launch` and change the following parameters:

* `map_update_condition` : `overlap` -> `distance`
* `map_update_distance` : `0.5` -> `5.0`

## Removing Warthog points

Open the file `~/ros2_ws/src/mapper_config_template/params/input_filters_config.yaml` and add the following lines:

```yaml
- BoundingBoxDataPointsFilter:
    xMin: -1.5
    xMax: 0.5
    yMin: -1
    yMax: 1
    zMin: -1
    zMax: 0.5
    removeInside: 1
```

## Removing dynamic points

Open the file `~/ros2_ws/src/mapper_config_template/params/map_post_filters_config.yaml` and add the following lines:

```yaml
- SurfaceNormalDataPointsFilter:
    knn: 15

- CutAtDescriptorThresholdDataPointsFilter:
    descName: probabilityDynamic
    useLargerThan: 1
    threshold: 0.8
```

Open the file `~/ros2_ws/src/mapper_config_template/launch/mapper.launch` and change the following parameter:

`compute_prob_dynamic` : `false` -> `true`

## Saving the map

```sh
ros2 service call /save_map norlab_icp_mapper_ros/srv/SaveMap "{map_file_name: {data: '$HOME/demo/demo.vtk'}}"
```

# Final Result

<p align="center">
   <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/3D_mapping/images/result.png" alt="drawing" width="600" height="400"/>
</p>

## Further information

A detailed tutorial about the YAML configuration file of libpointmatcher is available [here](https://github.com/ethz-asl/libpointmatcher/blob/master/doc/Configuration.md). Finally, a full list of the mapper parameters and their description can be found [here](https://github.com/norlab-ulaval/norlab_icp_mapper_ros/blob/master/README.md).
