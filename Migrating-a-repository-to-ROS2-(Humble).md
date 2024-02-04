# Before the migration
Before starting the migration of a repository to ROS 2, if you have the repository cloned on your computer, make sure that the version you have does not contain any local change and is up to date. If you don't have the repository cloned on your computer already, you can go ahead and clone it and jump directly to the next section of this tutorial.

It is possible to see if your local copy of the repository has been changed by running the following command in a terminal at the root of the repository:
```
git status
```
If you have no local change, the output should look something like this:
<p align="center">
   <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/ros2_migration/images/git_status_output.png" alt=""/>
</p>
If you do have local changes, either push them to Github or clear them using the following command before proceeding:

```
git reset --hard
```
Finally, make sure that you are on the `master` branch and pull the latest changes using the following commands:
```
git checkout master
git pull
```

# Migration
Before starting the migration of your repository, you need to create a new branch using the following command:
```
git checkout -b humble
```

You are now ready to migrate your repository to ROS 2! You can have a look at [libpointmatcher_ros](https://github.com/norlab-ulaval/libpointmatcher_ros), [norlab_icp_mapper_ros](https://github.com/norlab-ulaval/norlab_icp_mapper_ros) and [marmotte_mapping](https://github.com/norlab-ulaval/marmotte_mapping) to see how the migration of these pacakges was done.

Once you are done migrating your repository, add the files that need to be committed and commit them using the following commands:
```
git add <first_file_to_add>
git add <second_file_to_add>
...
git add <last_file_to_add>
git commit -m "Migrated to Humble."
```
You can then push your newly created branch to Github using the following command:
```
git push -u origin humble
```

# After the migration
Once everything is pushed, using a web browser, go to your repository page on Github.com. First, you will need to rename the `master` branch to `melodic`. To do so, go to the "Settings" tab of your repository (top right of the page)
<p align="center">
   <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/ros2_migration/images/settings.png" alt=""/>
</p>
and select branches in the left menu
<p align="center">
   <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/ros2_migration/images/branches.png" alt=""/>
</p>.
Then, click on the "Rename branch" button (to the right of `master`)
<p align="center">
   <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/ros2_migration/images/rename.png" alt=""/>
</p>
and change the name of the branch to `melodic`. Now, if you go back to the "Code" tab (top left of the page)
<p align="center">
   <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/ros2_migration/images/code.png" alt=""/>
</p>,
you should receive a notification that looks like this:
<p align="center">
   <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/ros2_migration/images/notification.png" alt=""/>
</p>.
Follow the instructions to make sure the renaming of the branch is also done on your local version of the repository. Finally, you will need to set the `humble` branch as default. To do this, go back to the "Branches" settings, click on the "Switch to another branch" button (to the right of `melodic`)
<p align="center">
   <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/ros2_migration/images/switch.png" alt=""/>
</p>
and select the `humble` branch. You are now done with the migration of your package to ROS 2, good job!

# How to migrate nodes

Here are some resources that give an overview of some things to consider while migrating a node :

* [Migration guide from ROS 1](https://docs.ros.org/en/foxy/The-ROS2-Project/Contributing/Migration-Guide.html#parameters)
* [Migrating launch files from ROS 1 to ROS 2](https://docs.ros.org/en/foxy/How-To-Guides/Launch-files-migration-guide.html)
* [Migrating YAML parameter files from ROS 1 to ROS 2](https://docs.ros.org/en/foxy/How-To-Guides/Parameters-YAML-files-migration-guide.html)


Here are some nodes that were migrated successfully from `melodic` (ROS1) to `humble` (ROS2):

* `norlab_icp_mapper_ros` ([Comparison](https://github.com/norlab-ulaval/norlab_icp_mapper_ros/compare/melodic...humble))
