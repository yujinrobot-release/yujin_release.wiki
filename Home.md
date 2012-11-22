## Instructions

* [[Release - Groovy Dry]]
* [[Release - Groovy Wet]]
* [[Release - Fuerte]]
* [[Rosdep]]
* [[Index]]

## Current Stacks

* **Groovy - Wet**
 * ros-groovy-zeroconf-msgs, ros-groovy-zeroconf-avahi
* **Groovy - Dry**
 * ros-groovy-ecl-tools|lite|core|navigation|manipulation [0.44.0]
 * ros-groovy-kobuki-msgs
 * ros-groovy-rocon-msgs [0.1.2]
* **Fuerte**
 * ros-fuerte-ecl-tools|lite|core|navigation|manipulation
 * ros-fuerte-zeroconf-msgs
 * ros-groovy-qt-ros

## Pending Stacks

* **Groovy - Wet**
 * ros-groovy-ecl-tools|lite|core|navigation|manipulation [upgrade to github catkinized versions]
 * ros-groovy-qt-ros [need to catkinize]
* **Groovy - Dry**
 * ros-groovy-kobuki [test-suite failing dependency]
 * ros-groovy-rocon-multimaster
* **Fuerte**
 * ros-fuerte-zeroconf-avahi-suite [still depending on old zeroconf_comms]
 * ros-fuerte-rocon-multimaster
 * ros-fuerte-rocon-msgs

## Tips

### Shadow Repository

Sometimes you want to grab the absolutely latest builds instead of the 2-4 week rotated releases. Change the apt-get repository to use 

> deb http://packages.ros.org/ros-shadow-fixed/ubuntu precise main

### Building Repository

Before things even go into shadow-fixed, you can find them on the building repo. These will go into shadow-fixed every time jenkins finishes a full sweep.

> http://50.28.27.175/repos/building/