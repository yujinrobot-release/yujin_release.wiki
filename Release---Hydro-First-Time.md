### Detailed Guide

* [Ros Wiki](http://wiki.ros.org/bloom/Tutorials/FirstTimeRelease)

### Preparations

```
sudo apt-get install python-bloom python-rosdep python-rospkg
```

### Stack Preparation

```
$ catkin_generate_changelog
# Do some cleanup, then get it ready with the next tagged number
$ catkin_tag_changelog
# Commit and push your changes
$ catkin_prepare_release --bump=patch
```

### Bloom Config Repo

Example below is for rocon_multimaster:

* Create a new repo at https://github.com/yujinrobot-release named rocon_multimaster-release. 
* Initialise it with a readme to save some work.
```
$ git clone https://github.com/yujinrobot-release/rocon_multimaster-release
$ cd rocon_multimaster-release
$ git-bloom-config new hydro
```
The configuration process will ask you a few questions, make sure you:

* Set Repository Name to your repo name (e.g. `rocon_multimaster`)
* Set Upstream repository URI to your code repo (e.g. `https://github.com/robotics-in-concert/rocon_multimaster.git`)
* Set Upstream Devel Branch to the branch you are releasing from (e.g. `hydro-devel` or `hydro`)
* Set ROS Distro to hydro.
* Set Release Repository Push URI to `https://github.com/yujinrobot/rocon_multimaster-release.git`.
```
$ git push --all; git push --tags
```

### Sending Details to Rosdistro

* Make a manual pull request to https://github.com/ros/rosdistro/blob/master/hydro/release.yaml
 * Add your repo, but leave out the version tag for now.
* Make a manual pull request to https://github.com/ros/rosdistro/blob/master/hydro/doc.yaml

### Bloom Release

```
$ git clone https://github.com/robotics-in-concert rocon_multimaster
$ bloom-release --track hydro --rosdistro hydro rocon_multimaster
```

* STOP at the point it asks you to make a pull request to rosdistro.
* Do a [pre-release](http://packages.ros.org/web/prerelease/create_job/hydro)
* If the pre-release succeeds, pull request to rosdistro
 * Or say 'n', fix and repeat.

### Update RosDistro

* Update the version field on rosdistro for your package with a pull request.
Once the pull requests are accepted:
