Welcome to the teamcv_ch3 wiki!

ROS Installation on Ubuntu: follow this [tutorial](http://wiki.ros.org/kinetic/Installation/Ubuntu)

Set-up a catkin workspace: follow these [tutorials](http://wiki.ros.org/ROS/Tutorials)

All sources should be in `catkin_ws/src`?

Use QtCreator:
* in `catkin_ws/src`, replace the symbolic link `CMakeLists.txt` by the real file
* open QtCreator **from a terminal** from the `catkin_ws/src`
* do the usual procedure

---

Visualize a ROS bag:
* in one terminal run: `roscore`
* in another terminal run: `rqt_bag`

---

Clone a specific branch:
* git clone <the url of the regular repository>
* list all the branches with: `git branch -a`
* switch to the desired branch with: `git checkout -b desired_branch origin/desired_branch`