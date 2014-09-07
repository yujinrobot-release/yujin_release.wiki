## Links

* [Info on ROS Answers](http://answers.ros.org/question/67345/build-debian-package-locally/)

## Example
 
To build my opencv2 3rd party package, go through the usual bloom process, and then in the release repo:

```
> sudo apt-get install git-buildpackage
> git checkout debian/ros-indigo-opencv_2.4.14-0_trusty
> git-buildpackage -uc -us --git-ignore-branch --git-ignore-new --git-upstream-tree=tag
```