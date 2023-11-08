Now that we installed ROS 2, it can be complicated to process ROS1 bags

## Convert to ROS 2 bags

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

## Malformed ROS 2 bags database files

You can have the following error message when using common commands with malformed ROS 2 rosbags

```
Error: database disk image is malformed
```

Follow [these steps](https://github.com/ros2/rosbag2/issues/1029) to recover them :

```sh
sudo apt install sqlite3
# Check for issues
sqlite3 /path/to/bag/bag.db3 "PRAGMA integrity_check;"

# Make a backup and open the database
 cp bag/bag.db3 bag/bag.db.bak
 sqlite3 bag/bag.db3
```

Commands in SQLITE3 :

```sql
.mode insert
.output bag/dump_all.sql
.dump
.exit
```

Use `grep` to extract the relevant transactions and load the content back into a new database:

```sh
cat bag/dump_all.sql | grep -v TRANSACTION | grep -v ROLLBACK | grep -v COMMIT > bag/dump_all_notrans.sql
sqlite3 bag/bag.db3 ".read bag/dump_all_notrans.sql"
# OR
cat dump_all_notrans.sql | sqlite3 database.db
```

You should now be able to reindex the bag

```sh
ros2 bag reindex bag/
```


