## Current Stacks

* **Dry**
 * ros-groovy-ecl-tools|lite|core|navigation|manipulation
 * ros-groovy-kobuki
 * ros-groovy-qt-ros

## Releasing - Dry

### Get the Sources

I've put the required sources into a rosinstaller in yujin_release for each ros version (following instructions [here](http://www.ros.org/wiki/release/Setup/Machine)). To download the release tools and our stacks to be released:

```
> sudo apt-get install python-rosdep python-rospkg python-rosinstall
> rosinstall /opt/release https://raw.github.com/yujinrobot/yujin_release/master/release-groovy.rosinstall
```

### Setting up the Repo

You have to put rules for each repo type in the releases stack as described [here](http://www.ros.org/wiki/release/Setup/Repository). Should only need to do this for any new git account or svn repo. Typically don't worry about it - already done.

Similarly you also have to write a rule for the stack that you want to release. If upgrading don't worry about it - already done. If adding a new stack, then simply copy one of the yujin/stonier stacks to suit. Remember to make `version: null`

### Upgrading a Release

* **Version bump** : update the version number in each stack `CMakeLists.txt`
* [Prerelease](http://packages.ros.org/prerelease/) : submit the stack for a trial run (quite broken right now - middle of groovy beta).
* **Release** : create new versioned release (use the same version number as above).

```
rosrelease-legacy zeroconf_avahi_suite 0.1.6 groovy
```

This will create a version tag, distro named branch on your repo.

**Specific Issues**

* **ecl_xxx** : needs a version bump in `ecl_build/cmake/ecl_package.cmake`, also versions.dox.
* **qt_ros** : do not release any new versions of this stack - the last released version was 'dry', i.e. rosbuild. The master branch is now 'wet', i.e. catkinized. We have to wait a bit before we can do catkin releases.

## Releasing - Wet [Catkin]

ToDo

## References

1. [Wiki](http://www.ros.org/wiki/release) - dry instructions
2. [Hudson](http://build.willowgarage.com/) - dry builds
3. [Bloom](http://ros-infrastructure.github.com/bloom/) - wet instructions
4. [Jenkins](http://jenkins.willowgarage.com:8080) - wet builds
5. [DebBuild List](http://www.ros.org/debbuild/) - list of current build status'.
6. [Build System SIG](https://groups.google.com/forum/?fromgroups=#!forum/ros-sig-buildsystem)

## Tips

### Shadow Repository

Sometimes you want to grab the absolutely latest builds instead of the 2-4 week rotated releases. Change the apt-get repository to use 

> deb http://packages.ros.org/ros-shadow-fixed/ubuntu precise main


## Local PreReleases

Haven't tried these yet, but it should be possible to do local prerelease tests in a chroot.

* http://www.ros.org/wiki/jenkins_scripts