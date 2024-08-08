1. Turn on bracker (when the warthog is outside)

2. connect to the Atlans-C INS: <br/>
[192.168.0.4](http://192.168.0.4) <br/>
3. Check the alignment status : <br/>
&nbsp; ↳ setup <br/>
&nbsp;&nbsp;&nbsp; ↳ DMI calibration<br/>
Make sure the external sensors GPS box is `ON`

or use: 
```
ros2 topic echo /benchmark_atlansc/diagnostics
```

4. If you are using `NTRIP corrections` enable it by connecting to the Septentrio GPS:<br/>
[192.168.0.6](http://192.168.0.6) <br/>
&nbsp; ↳ corrections

5. Initialisation phase: Drive the robot (idealy in 8 shapes) and wait for the alignement to be `fine alignment` or `optimal alignment` if you are using `NTRIP corrections`.

6. Once it is initialized launch the INS from [imu benchmarking](https://github.com/norlab-ulaval/imu_benchmarking/tree/master) repos using:
```
ros2 launch imu_benchmarking atlansc_launch.xml
```


Old repos:
> ixblue_ins_stdbind_driver et ixblue_stdbind_decoder



