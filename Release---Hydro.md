### Links & Resources

* [[Release - Hydro First Time]]
* [[http://www.ros.org/debbuild/hydro.html|DebBuild List]]

### Stack Preparation

```
$ catkin_generate_changelog
# Do some cleanup, then get it ready with the next tagged number
$ catkin_tag_changelog
# Commit and push your changes
$ catkin_prepare_release --bump=patch
```


### Bloom Release

This example is for rocon_multimaster

```
$ git clone https://github.com/robotics-in-concert rocon_multimaster
$ bloom-release --track hydro --rosdistro hydro rocon_multimaster
```