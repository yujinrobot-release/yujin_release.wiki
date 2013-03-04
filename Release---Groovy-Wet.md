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

* Set version and create tag
```
> cd rocon_msgs
> catkin_package_version --bump patch
> git commit -a -m "0.1.1"
> git push
> git tag 0.1.1 -m "first catkin release."
> git push --tags
```

* Add a rosinstall for your repos to rosdistro's [doc](https://github.com/ros/rosdistro/tree/master/doc/groovy) for wiki documentation indexing.
* Add the git url to rosdistro's [groovy-devel.yaml](https://github.com/ros/rosdistro/blob/master/releases/groovy-devel.yaml) - this helps the prerelease indexer. Once these pull requests have been accepted, you can pre-release.
* [Prerelease](http://packages.ros.org/web/prerelease/create_job/groovy) : submit the stack(s) for a trial run

Now to start releasing, i.e. **blooming**.

* Create a new repo at https://github.com/yujinrobot-release named rocon_multimaster-release. Initialise it with a readme to save some work.

Then just follow the [official instructions](http://ros.org/wiki/bloom/Tutorials/FirstTimeRelease). Important points when you create a new track (git-bloom-config):

 * Set the repository name exactly to your repo name (e.g. 'kobuki'), not 'upstream' - convenience thing only.
 * Upstream URI is your source repository uri (e.g. https://github.com/yujinrobot/kobuki)
 * Use auto and make sure the upstream development branch is correct (e.g. groovy-devel)

Test it with a release, and then push everything in the release repo as the instructions say.

```
> git push --all && git push --tags
```

* Add info to rosdistro's [groovy.yaml](https://github.com/ros/rosdistro/blob/master/releases/groovy-devel.yaml), the build farm will then start automatically making releases for you.

## Version Bump/Rebuild

I typically create some scripts which help the process in yujin_release/catkin.
For your package(s):

 * Create a new folder and copy across the Makefile from one of the other folders.
 * Replace the name of your stacks in the Makefile.
 * Get all the sources and make sure they've been configured appropriately.

```
> make clone
```

 * You might want to isolate a stack (just use one name in the REPO variable in the Makefile) for the bloom step.
 * [Prerelease](http://packages.ros.org/web/prerelease/create_job/groovy) : submit the stack(s) for a trial run
 * Set version and create tag

TODO Update this to use catkin_prepare_release

```
> cd rocon_msgs
> catkin_package_version --bump patch
> git commit -a -m "0.1.7"
> git push
> git tag 0.1.7 -m "first catkin release."
> git push --tags
```

 * Bloom it

> make bloom

* Update your repo version numbers and package lists in [https://github.com/ros/rosdistro/tree/master/releases](rosdistro) in groovy.yaml

## References

TODO : add 

1. [Bloom](http://ros-infrastructure.github.com/bloom/) - wet instructions
2. [Bloom First Release Instructions](http://ros.org/wiki/bloom/Tutorials/FirstTimeRelease)
3. [Bloom Release Instructions](http://ros.org/wiki/bloom/Tutorials/ReleaseCatkinPackage)
4. [Jenkins](http://jenkins.willowgarage.com:8080) - wet builds
5. [DebBuild List](http://www.ros.org/debbuild/) - list of current build status'.
6. [Build System SIG](https://groups.google.com/forum/?fromgroups=#!forum/ros-sig-buildsystem)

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