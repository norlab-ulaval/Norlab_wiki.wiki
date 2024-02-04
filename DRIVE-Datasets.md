This page is dedicated to sharing our datasets for our paper entitled ["DRIVE: Data-driven Robot Input Vector Exploration"](https://doi.org/10.48550/arXiv.2309.10718). 
The datasets for each experiment are available in post-processed [Pandas](https://pandas.pydata.org/) data frames. 
The protocol code used to automate dataset gathering [is available open-source](https://github.com/norlab-ulaval/DRIVE).

<p align="center">
  <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Datasets/DRIVE/DRIVE_thumbnail.jpg" />
</p>

* Husky Snow  [Dataframe](http://norlab.s3.valeria.science/drive_dataset/husky_snow_dataframe.pkl/husky_snow_dataframe.pkl?AWSAccessKeyId=5V3YMT506FUVIZE75QOB&Expires=7743997664&Signature=sSrcg%2FwMHD%2BPFBkajAvy3fnNIDw%3D)
* Husky Tile [Dataframe](http://norlab.s3.valeria.science/drive_dataset/husky_tile_dataframe.pkl/husky_tile_dataframe.pkl?AWSAccessKeyId=5V3YMT506FUVIZE75QOB&Expires=7743997687&Signature=dkHyeZX1PlY2B4CKtAUlT4v6V58%3D)
* HD2 Snow [Dataframe](http://norlab.s3.valeria.science/drive_dataset/hd2_snow_dataframe.pkl/hd2_snow_dataframe.pkl?AWSAccessKeyId=5V3YMT506FUVIZE75QOB&Expires=7743997526&Signature=16pVuWR81mWshy2ljxusLog8GT8%3D)
* HD2 Tile [Dataframe](http://norlab.s3.valeria.science/drive_dataset/hd2_tile_dataframe.pkl/hd2_tile_dataframe.pkl?AWSAccessKeyId=5V3YMT506FUVIZE75QOB&Expires=7743997406&Signature=dSIn4i1aH7YHkxxeDw7UxjzcC0E%3D)
* Warthog Gravel [Dataframe](http://norlab.s3.valeria.science/drive_dataset/warthog_gravel_dataframe.pkl/warthog_gravel_dataframe.pkl?AWSAccessKeyId=5V3YMT506FUVIZE75QOB&Expires=7743997725&Signature=v%2Bf8dp1aNDTXuYmA0%2FwbqfVbrSo%3D)
* Warthog Ice [Dataframe](http://norlab.s3.valeria.science/drive_dataset/warthog_ice_dataframe.pkl/warthog_ice_dataframe.pkl?AWSAccessKeyId=5V3YMT506FUVIZE75QOB&Expires=7743997749&Signature=F5JyCbsOBZC1UyYvqQJDwHlwwO0%3D)

For each Dataframe, each row represents a two-second training step. Each set of three consecutive rows represent a 6-second training interval, consisting of one transitory training step and two steady training steps. For each column, we have the data sampled at a rate of 20 Hz, leading to 40 timesteps for each training step. We provide our Ground-truth localization as well as smoothed ground-truth velocity and acceleration for training models. We also provide commanded and measured wheel and body velocities. Lastly, we provide the pre-computed single-step body slip velocity, which can be used to train learned slip models. To extract a specific set of data from the Dataframe, the following Python code can be used : 

```python
idd_body_vel_x_str_list = []
idd_body_vel_y_str_list = []
idd_body_vel_yaw_str_list = []
for i in range(0, 40):
    str_idd_vel_x_i = 'idd_vel_x_' + str(i)
    str_idd_vel_y_i = 'idd_vel_y_' + str(i)
    str_idd_vel_yaw_i = 'idd_vel_yaw_' + str(i)
    idd_body_vel_x_str_list.append(str_idd_vel_x_i)
    idd_body_vel_y_str_list.append(str_idd_vel_y_i)
    idd_body_vel_yaw_str_list.append(str_idd_vel_yaw_i)
idd_body_vel_x_array = dataframe[idd_body_vel_x_str_list].to_numpy()
idd_body_vel_y_array = dataframe[idd_body_vel_y_str_list].to_numpy()
idd_body_vel_yaw_array = dataframe[idd_body_vel_yaw_str_list].to_numpy()
```