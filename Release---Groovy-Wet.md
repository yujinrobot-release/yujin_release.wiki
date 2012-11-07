## Instructions

* Install `python-bloom`
* Create a new repo at https://github.com/organizations/yujinrobot-release
* Initialise the repo

```
> mkdir ~/foo-release
> cd ~/foo-release
> git init .
> touch README.md
> git add README.md
> git commit -m "first commit message"
> git remote add origin https://github.com/organizations/yujinrobot-release/foo-release.git
> git push origin master
```

* Tell bloom where our real repo is:

```
> git bloom-config https://github.com/bar/foo.git git groovy-devel
```

## References

1. [Bloom](http://ros-infrastructure.github.com/bloom/) - wet instructions
2. [Jenkins](http://jenkins.willowgarage.com:8080) - wet builds
3. [DebBuild List](http://www.ros.org/debbuild/) - list of current build status'.
4. [Build System SIG](https://groups.google.com/forum/?fromgroups=#!forum/ros-sig-buildsystem)