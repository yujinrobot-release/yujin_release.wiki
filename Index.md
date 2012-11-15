```
> git clone git@github.com:yujinrobot/rosdistro.git
> cd rosdistro
> git remote add upstream https://github.com/ros/rosdistro.git
> git fetch upstream
```

Make sure our rosdistro fork is up to date:

```
> git merge upstream/master
> git push origin master
```

## Adding Rules

In `rosdistro/doc` add the files you need, commit, push and then go to our [rosdistro fork](https://github.com/yujinrobot/rosdistro) and issue a pull request.