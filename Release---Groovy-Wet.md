## Preparing your Package

* Make sure you do a version bump in `package.xml`.
* Update a `groovy-devel` branch and a new tag matching the version in your package.xml:

```
> cd ~/foo
> git tag 0.1.7 -m "first catkin release."
> git push --tags
> git checkout -b groovy-devel
> git push origin groovy-devel
```

Note: if you need to delete tag or branch first,

```
> git tag -d 0.1.7
> git push origin :refs/tags/0.1.7
> git push origin --delete groovy-devel
```

## Registering your package

* https://github.com/ros/rosdistro/tree/master/releases

Visit the above link, click on groovy-devel.yaml and groovy.yaml in turn, edit the file, make the changes and process (immediately spins a pull request).

## Testing Your Package

* [Prerelease](http://packages.ros.org/prerelease/) : submit the stack for a trial run

## Instructions

* Install `python-bloom`
* Create a new repo at https://github.com/yujinrobot-release
* Initialise the repo

```
> mkdir ~/zeroconf_msgs-release
> cd ~/zeroconf_msgs-release
> git init .
> touch README.md
> git add README.md
> git commit -m "first commit message"
> git remote add origin https://github.com/yujinrobot-release/zeroconf_msgs-release.git
> git push -u origin master
```

* Tell bloom where our real repo is:

```
> git bloom-config https://github.com/stonier/zeroconf_msgs.git git groovy-devel
```

* Tell it to build debian rules (remove the specific --distros later, also might want to add a --prefix with version number here?):

```
> git bloom-release rosdebian groovy --distros precise
> git push --all && git push --tag
```

* Testing

```
> git checkout debian/ros-groovy-zeroconf_msgs_0.1.8-0_precise
> git-buildpackage -uc -us --git-ignore-branch
```

## References

1. [Bloom](http://ros-infrastructure.github.com/bloom/) - wet instructions
2. [Jenkins](http://jenkins.willowgarage.com:8080) - wet builds
3. [DebBuild List](http://www.ros.org/debbuild/) - list of current build status'.
4. [Build System SIG](https://groups.google.com/forum/?fromgroups=#!forum/ros-sig-buildsystem)

## Troubleshooting

*Could not resolve rosdep key xxx*

Probably you need to re-initialise your rosdep database for groovy. 

```
> sudo rm /etc/ros/rosdep/sources.list.d/20-default.list 
> sudo rosdep init
> rosdep update
```