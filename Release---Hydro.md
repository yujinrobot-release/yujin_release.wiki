## Preparations

```
sudo apt-get install python-bloom python-rosdep python-rospkg
```

## First Time

* [Ros Wiki](http://wiki.ros.org/bloom/Tutorials/FirstTimeRelease)

**Stack Preperation**

```
$ catkin_generate_changelog
# Do some cleanup, then get it ready with the next tagged number
$ catkin_tag_changelog
$ catkin_prepare_release --bump=patch
```

**Bloom Release Repo**

* Create a new repo at https://github.com/yujinrobot-release named rocon_multimaster-release. 
* Initialise it with a readme to save some work.