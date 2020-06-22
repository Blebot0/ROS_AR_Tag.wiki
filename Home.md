### Welcome to the ROS_AR_Tag wiki!

***


###  Pre-required Knowledge: Beginner Proefficiency with ROS, Gazebo, and Rviz

###  Goal: Detecting AR tags and finding their poses using Ros Alvar pkg

***


* Started off with making a catkin workspace called ar_tag

* Made a simple gazebo bot with a camera, IMU and GPS and launched it on Gazebo.

* Created a 9cm x 9cm Alvar tag using the Ros pkg.

* Used Blender to set up that tag on a cuboid of 9cm x 9cm x 1cm as its texture and used UV editing to set it up

* Exported the file in Collada format (.dae) and added the mesh into the Gazebo World

* Made separate launch files for the bot, the ar tag and the ar tag detection (ar_track.launch)

* Added all of them to a new launch file called world.launch

* Made a script for the Pose of the Ar_tag and visualized it on Rviz using /visualization_marker topic
