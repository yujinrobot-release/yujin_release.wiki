# Overview

These instructions are for building from a fork where I can make minor changes. The alternative is to inject a package.xml in via the release repo.

# Links & Resources

* [http://wiki.ros.org/bloom/Tutorials/ReleaseThirdParty](ROS Wiki - Release Third Party)
* [http://www.ros.org/reps/rep-0136.html](REP 136 - Releasing 3rd Party)

# Modified Files

## Package.xml

Needs a build type, build depend on cmake, run depend on catkin and any rosdeps you require, e.g.

```
<package>
  <name>ceres-solver</name>
  <version>0.10.0</version>
  <description>
   Ceres Solver - A non-linear least squares minimizer
  </description>
  <url type="repository">https://github.com/stonier/ceres-solver</url>
  <url type="bugtracker">http://code.google.com/p/ceres-solver/issues/list</url>
  <maintainer email="d.stonier@gmail.com">Daniel Stonier</maintainer>
  <license>New BSD</license>

  <buildtool_depend>cmake</buildtool_depend>

  <build_depend>libgflags-dev</build_depend>
  <build_depend>libgoogle-glog-dev</build_depend>
  <build_depend>liblapack-dev</build_depend>
  <build_depend>libblas-dev</build_depend>
  <build_depend>tbb</build_depend>
  <build_depend>suitesparse</build_depend>

  <run_depend>catkin</run_depend>
  <run_depend>libgflags-dev</run_depend>
  <run_depend>libgoogle-glog-dev</run_depend>
  <run_depend>liblapack-dev</run_depend>
  <run_depend>libblas-dev</run_depend>
  <run_depend>tbb</run_depend>
  <run_depend>suitesparse</run_depend>

  <export>
    <build_type>cmake</build_type>
  </export>

</package>
```

## CMakeLists.txt

```
install(FILES package.xml DESTINATION share/ceres-solver)
```

# Bloom

* Create a [new repository](https://github.com/organizations/yujinrobot-release/repositories/new) on github.
 * Initialise it with a README.
* Clone the release repository locally and configure it with bloom for indigo.

```
> git clone https://github.com/yujinrobot-release/ceres_solver-release
> cd ceres-solver-release
> bloom-release --rosdistro indigo --track indigo ceres_solver --edit
```
