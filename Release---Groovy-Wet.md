## Preparations

* Install `python-bloom`
* Make sure `rosdep`, `rospkg` are up to date.

## First Time

* If you haven't already, set your default branch as groovy-devel.

```
> git clone https://github.com/robotics-in-concert/rocon_multimaster.git
> cd rocon_multimaster
> git checkout -b groovy-devel
> git push origin groovy-devel
```

* Set it as your default on the github web page (in the Settings tab)
* Delete the master branch

```
> git branch -d master
> git push origin --delete master
```

* Add a rosinstall for your repos to rosdistro's [doc](https://github.com/ros/rosdistro/tree/master/doc/groovy) for wiki documentation indexing.
* Add the git url to rosdistro's [groovy-devel.yaml](https://github.com/ros/rosdistro/blob/master/releases/groovy-devel.yaml) - this helps the prerelease indexer.
* [Prerelease](http://packages.ros.org/web/prerelease/create_job/groovy) : submit the stack(s) for a trial run

* Set version and create tag
```
> cd rocon_msgs
> catkin_package_version --bump patch
> git commit -a -m "0.1.7"
> git push
> git tag 0.1.7 -m "first catkin release."
> git push --tags
```

* Add info to rosdistro's [groovy.yaml](https://github.com/ros/rosdistro/blob/master/releases/groovy-devel.yaml) - this helps the release farm match your bloom builds (TODO: this should probably be pushed till after you bloomed privately).
* Create a new repo at https://github.com/yujinrobot-release named rocon_multimaster-release. Initialise it with a readme to save some work.

* Bloom it

```
> cd zeroconf_msgs-release
> git bloom-config https://github.com/stonier/zeroconf_msgs.git git groovy-devel
> git bloom-release rosdebian groovy
> git push --all && git push --tag
```

* Register your package at https://github.com/ros/rosdistro/tree/master/releases
 * Click on groovy-devel.yaml and groovy.yaml, edit, insert ??? and process (immediately spins a pull request).

## Version Bump/Rebuild

* If you're doing a code bump, make sure you do the version bump in `package.xml`.
 * If only doing a rebuild, then increment the rebuild number below.
* New tag and branch (if rebuilding, delete these first, see Troubleshooting section)

```
> git tag 0.1.7 -m "first catkin release."
> git push --tags
# Delete the old groovy-devel and remake
> git push origin --delete groovy-devel
> git checkout -b groovy-devel
> git push origin groovy-devel
```

* [Prerelease](http://packages.ros.org/prerelease/) : submit the stack for a trial run
* Clone the release repo and bloom it

```
> git clone https://github.com/yujinrobot-release/zeroconf_msgs-release.git
> cd zeroconf_msgs-release
> git bloom-release rosdebian groovy
# If you're doing a build-rerun only, set the build increment number (e.g. 0.50.0-0, 0.50.0-1)
# git bloom-release rosdebian -i 1 groovy
> git push --all && git push --tag
```

* Update your repo in [https://github.com/ros/rosdistro/tree/master/releases](rosdistro) in groovy.yaml

## Testing

```
> cd zeroconf_msgs-release
> git checkout debian/ros-groovy-zeroconf-msgs_0.1.8-0_precise
> git-buildpackage -uc -us --git-ignore-branch
```

## References

1. [Bloom](http://ros-infrastructure.github.com/bloom/) - wet instructions
2. [Jenkins](http://jenkins.willowgarage.com:8080) - wet builds
3. [DebBuild List](http://www.ros.org/debbuild/) - list of current build status'.
4. [Build System SIG](https://groups.google.com/forum/?fromgroups=#!forum/ros-sig-buildsystem)

**Specific Issues**

* **ecl_xxx** : needs a version bump in `ecl_build/cmake/ecl_package.cmake`, also versions.dox.

## Troubleshooting

*Could not resolve rosdep key xxx*

Probably you need to re-initialise your rosdep database for groovy. 

```
> sudo rm /etc/ros/rosdep/sources.list.d/20-default.list 
> sudo rosdep init
> rosdep update
```

If you need to delete tag or branch first,

```
> git tag -d 0.1.7
> git push origin :refs/tags/0.1.7
> git push origin --delete groovy-devel
```