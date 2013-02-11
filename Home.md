## Instructions

* [[Release - Groovy Wet]] - catkin stacks.
* [[Release - Groovy Dry]]
* [[Release - Fuerte]]
* [[Rosdep]]
* [[Index]]

## Current Stacks

**Groovy - Wet**

[kobuki](http://ros.org/wiki/kobuki/ChangeList)

<table>
 <tr>
   <td>ecl-tools</td><td>0.50.1</td>
   <td>ecl-lite</td><td>0.50.3</td>
   <td>ecl-core</td><td>0.50.3</td>
 </tr>
 <tr>
   <td>ecl-manipulation</td><td>0.50.1</td>
   <td>ecl-navigation</td><td>0.50.2</td>
 </tr>
 <tr>
   <td><a href="http://ros.org/wiki/kobuki_msgs/ChangeList">kobuki_msgs</a></td><td>0.3.1</td>
   <td><a href="http://ros.org/wiki/kobuki/ChangeList">kobuki</a></td><td>0.3.4</td>
 </tr>
 <tr>
   <td>rocon-msgs</td><td>0.3.0</td>
   <td>rocon-multimaster</td><td>0.3.0</td>
   <td>rocon-rqt-plungins</td><td>0.3.0</td>
 </tr>
 <tr>
   <td>rocon-app-platform</td><td>0.3.0</td>
   <td>rocon-concert</td><td>0.3.0</td>
   <td>rocon-tutorials</td><td>-</td>
 </tr>
 <tr>
   <td>yujin-ocs</td><td>0.2.2</td>
 </tr>
 <tr>
   <td>zeroconf-msgs</td><td>0.2.0</td>
   <td>zeroconf-avahi-suite</td><td>0.2.1</td>
 </tr>
</table>

* **Groovy - Dry**
 * turtlebot-create [2.0.0]
 * turtlebot-create-desktop [2.0.0]
 * ros-groovy-kobuki-description [0.3.0]
 * ros-groovy-kobuki-desktop [0.1.2]
 * turtlebot-viz [1.9.1]
 * turtlebot [1.9.1]
 * turtlebot-apps [1.9.0]
 * turtlebot-simulator [1.9.0]

* **Fuerte**
 * ros-fuerte-ecl-tools|lite|core|navigation|manipulation [0.44.0]
 * ros-fuerte-zeroconf-avahi-suite [0.1.9]
 * ros-fuerte-zeroconf-msgs [0.1.9]
 * ros-fuerte-rocon-multimaster [0.1.8]
 * ros-fuerte-rocon-msgs [0.1.4]
 * ros-groovy-kobuki [0.1.8]
 * ros-groovy-kobuki-msgs [0.1.2]
 * ros-fuerte-qt-ros [0.1.1]

## Pending Stacks

* **Groovy - Wet**
 * qt-ros [need to catkinize]

## Tips

### Is It In Queue?

Jenkins scans updates to rosdistro to look for new things it should build - to see whether it has been picked up, visit 

> http://jenkins.willowgarage.com:8080/job/groovy-reconfigure-release-jobs/

### Shadow Repository

Sometimes you want to grab the absolutely latest builds instead of the 2-4 week rotated releases. Change the apt-get repository to use 

> deb http://packages.ros.org/ros-shadow-fixed/ubuntu precise main

### Building Repository

Before things even go into shadow-fixed, you can find them on the building repo. These will go into shadow-fixed every time jenkins finishes a full sweep.

> http://50.28.27.175/repos/building/

### Status Updates
### Shadow Repository

Sometimes you want to grab the absolutely latest builds instead of the 2-4 week rotated releases. Change the apt-get repository to use 

> deb http://packages.ros.org/ros-shadow-fixed/ubuntu precise main

### Building Repository

Before things even go into shadow-fixed, you can find them on the building repo. These will go into shadow-fixed every time jenkins finishes a full sweep.

> http://50.28.27.175/repos/building/

### Source Tarballs ###

Can find the packaged source tarballs here.

> https://code.ros.org/svn/release/download/stacks/

### Status Updates

> http://www.ros.org/debbuild/

## Private Jenkins

* [jenkins_tools](http://www.ros.org/wiki/jenkins_tools)