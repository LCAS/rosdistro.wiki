

## Releasing to the L-CAS Build Farm (Recommended Way)

1. __Prepare you repository (changelogs and tags)__:
    This step involves creating changelogs from `git log` and then bumping the version and tagging the version (making a git release). More details in this [simple guide](http://wiki.ros.org/bloom/Tutorials/ReleaseCatkinPackage#bloom.2BAC8-Tutorials.2BAC8-PrepareUpstream.Preparing_the_Upstream_Repository). Usually this just involves the following steps:
    1. `catkin_generate_changelog` to generate Debian Changelogs (you may have to add `--all`, when no previous changelogs exist)
    1. add all the changelogs to be committed, e.g. `find -name CHANGELOG.rst | xargs git add`
    1. `git commit -m "updated Changelogs"` to commit the new logs
    1. `catkin_prepare_release` to bump the version number and tag the source with it (with `--bump {major|minor|patch}` to choose which version part to increase)
1. __Invoke bloom through the release wizard__ (which builds the respective Debian control files etc)
    * First important disclaimer: The "release wizard" only works after a first release has been made manually. The first release requires a few more steps (setting up a release repository etc) and for now, please liaise with Marc Hanheide to get a first release out. After that, you can release new versions as below.
    1. Goto to https://lcas.github.io/rosdistro/, choose the distribution to release to, enter the name of your repository (auto-completes valid names) and hit release (please leave the answer to the question _"Which part of the version string to bump in upstream repository?"_ at its default, as you have already prepared your upstream repo in step 1.
    1. You can _alternatively_ run `bloom_release` yourself (but you must make sure everything is properly configured for the L-CAS repo first for this, so this is not recommended, see below).

The release wizard at https://lcas.github.io/rosdistro/ _can_ also do the first step for you, but only if the system user has write access to _your_ repository. If it has (e.g. because your repo is in the LCAS organisation), then the process can be done entirely through the release wizard, by changing the option to _"Which part of the version string to bump in upstream repository?"_ to what you want it to be.

---

## Releasing to the L-CAS Build Farm (Manual, deprecated)

__Better follow the guide above and ignore this part__

1. Make sure you have configured your system to use the L-CAS ROS index and rosdep (follow the instructions at on [Developing in the L-CAS Environment](https://github.com/LCAS/rosdistro/wiki#developing-in-the-l-cas-environment)).
1. simply follow this [simple guide](http://wiki.ros.org/bloom/Tutorials/ReleaseCatkinPackage#bloom.2BAC8-Tutorials.2BAC8-PrepareUpstream.Preparing_the_Upstream_Repository) to prepare your upstream repository. Usually this involved the following steps:
  1. `catkin_generate_changelog` to generate Debian Changelogs from `git log`
  1. `git commit -a -m "updated Changelogs"` to commit the new logs
  1. `catkin_prepare_release` to bump the version number and tag the source with it (with `--bump {major|minor|patch}` to choose which version part to increase)
1. run `bloom-release` as described [here](http://wiki.ros.org/bloom/Tutorials/ReleaseCatkinPackage#Release_the_catkin_Package), usually something like this: `bloom-release mongodb_store -t kinetic -r kinetic` with `kinetic` replaced by `melodic` where needed and `mongodb_store` replaces with the name of your repository as configured in https://github.com/lcas/rosdistro

## Release to the official ROS rosdistro

__Disclaimer: Usually you don't do this, but the software management team will release version that are considered stable to the official repos__

Same steps as above, but the `bloom-release` command needs another environment variable to be defined: 

```
ROSDISTRO_INDEX_URL=https://raw.github.com/ros/rosdistro/master/index.yaml bloom-release mongodb_store -r indigo -t indigo
```