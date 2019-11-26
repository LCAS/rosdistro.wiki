# The L-CAS Ubuntu/ROS disitribution

The [L-CAS](https://lcas.lincoln.ac.uk/wp) build farm generates and provides Ubuntu packages for Ubuntu 16.04 (ROS Kinetic) and Ubuntu 18.04 (ROS Melodic), both for 64 bit architectures (`amd64`). L-CAS hosts these Ubuntu binary  packages for general use (unless specifically available only in [_restricted_ repositories](#restricted-repositories)), but all software comes without warranties. The licenses of the respective software packages are unaffected by the availability of binaries in this repository. The L-CAS distribution is build upon LTS releases of Ubuntu and ROS respectively and directly uses them.

It also offers Continuous Integration services for software developed by [L-CAS](https://lcas.lincoln.ac.uk/wp) and affiliated partners and industries.

## batch install

The ['lcas-rosdistro.setup.bash`](https://github.com/LCAS/rosdistro/blob/master/lcas-rosdistro-setup.sh) script is an easy way to configure a system completely very quickly (does all the steps below):

To make it simple, just copy this and paste in your shell:

1. `sudo ls` (this is just to cache you admin password for the next steps)
1. `sudo apt-get update && sudo apt-get install curl` (curl is required for the next step)
1. `curl https://raw.githubusercontent.com/LCAS/rosdistro/master/lcas-rosdistro-setup.sh | bash -` (should install everything required)

If the above has worked, there's no need to read any further.

## Using the L-CAS repository (if you just want to use our software)

__The recommended installation is via [batch install](#batch-install) detailed above. Here are the manual steps (but it's quick and easy nonetheless).__

These steps are for a system administrator who wants to install L-CAS' released packages:

1. _probably can be skipped:_ [Install Ubuntu](https://ubuntu.com/download/desktop). Ensure you only install versions of Ubuntu supported by the L-CAS distribution. These are the LTS releases of Ubuntu for the amd64 architecture only! Currently we support Ubuntu 16.04 (ROS Kinetic) and Ubuntu 18.04 (ROS Melodic).

1. Enable the generic ROS repositories: Details to be found under `1. Installation` at http://wiki.ros.org/kinetic/Installation/Ubuntu#Installation, but here the gist of it:

    ```
    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
    curl -sSL 'http://keyserver.ubuntu.com/pks/lookup?op=get&search=0xC1CF6E31E6BADE8868B172B4F42ED6FBAB17C654' | sudo apt-key add -
    ```   

1. Enable the L-CAS public repositories:

    ```
    curl -s http://lcas.lincoln.ac.uk/repos/public.key | sudo apt-key add -
    sudo apt-add-repository http://lcas.lincoln.ac.uk/ubuntu/main
    ```
1. _somewhat optional:_ Add the [NVIDIA (CUDA) repositories](https://developer.nvidia.com/cuda-downloads). This is only needed for Ubuntu 18.04 and only if you intend to install packages that depend on CUDA. Safe bet if using Ubuntu 18.04 is to just enable these as well (won't hurt) and then also all packages requiring CUDA are available. Detailed instructions are [here](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=debnetwork), but this will do:

    ```
    curl -s https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/7fa2af80.pub | sudo apt-key add - 
    sudo add-apt-repository "deb http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/ /"
    ```
       
      
1. update your index: 

   ```sudo apt-get update```

1. install any packages you want using `sudo apt-get install <pkg-name>`
    * For *our* packages available for ROS kinetic on Ubuntu 16.04LTS, see [released packages 'kinetic'](repos-kinetic)
    * For *our* packages available for ROS melodic on Ubuntu 18.04LTS, see [released packages 'melodic'](repos-melodic)

### restricted repositories
Some packages are *not* released publicly, but sit in their own restricted repository. That repository can be added *in addition* to the one above with:

```sudo apt-add-repository https://restricted:PASSWORD@lcas.lincoln.ac.uk/ubuntu/restricted```

Obviously, `PASSWORD` will not be published here, request it from marc@hanheide.net if you believe you should have it. Also, please not you need to have `apt-transport-https` installed beforehand, e.g. by `sudo apt-get install apt-transport-https`.



***

__DISCLAIMER: If you just want to use L-CAS software, no need to read further than this. _You are ready to go!_ The following is for people who want to develop and release L-CAS software.__

***

# Developing in the L-CAS environment

We assume the previous steps of installing packages to have completed successfully here.

## One time setup on a computer (by sys admin)

In order to resolve packages that are _not_ in the official ROS repositories, but in L-CAS' own, you need to make `rosdep` aware of this. 

1. Initialise the rosdep system globally: `sudo rosdep init`
1. overwrite with L-CAS dependencies: 
    ```
    sudo curl -o /etc/ros/rosdep/sources.list.d/20-default.list https://raw.githubusercontent.com/LCAS/rosdistro/master/rosdep/sources.list.d/20-default.list
    sudo curl -o /etc/ros/rosdep/sources.list.d/50-lcas.list https://raw.githubusercontent.com/LCAS/rosdistro/master/rosdep/sources.list.d/50-lcas.list
    ```

## One time setup in a user's account (for a developer)

The ROS index plays a vital role in any ROS system. L-CAS uses its own [ROS distro](https://github.com/lcas/rosdistro) configuration, which is the central configuration place listing _all_ packages available for a ROS distribution. Our L-CAS fork of rosdistro is regularly (daily) updated, pulling in changes from the official [ROS distro](https://github.com/ros/rosdistro), but has our own packages added.

1. Tell ROS to use L-CAS' own ROS index! Put the following in `~/.config/rosdistro/config.yaml`:

    ```
    index_url: https://raw.github.com/lcas/rosdistro/master/index.yaml
    ```
    easy one-liner: `mkdir -p ~/.config/rosdistro && echo "index_url: https://raw.github.com/lcas/rosdistro/master/index.yaml" >> ~/.config/rosdistro/config.yaml`

1. update your rosdep cache:`rosdep update`

## Releasing to the L-CAS Build Farm (Recommended Way)

1. __Prepare you repository (changelogs and tags)__:
    This step involves creating changelogs from `git log` and then bumping the version and tagging the version (making a git release). More details in this [simple guide](http://wiki.ros.org/bloom/Tutorials/ReleaseCatkinPackage#bloom.2BAC8-Tutorials.2BAC8-PrepareUpstream.Preparing_the_Upstream_Repository). Usually this just involves the following steps:
    1. `catkin_generate_changelog` to generate Debian Changelogs (you may have to add `--all`, when no previous changelogs exist)
    1. add all the changelogs to be committed, e.g. `find -name CHANGELOG.rst | xargs git add`
    1. `git commit -m "updated Changelogs"` to commit the new logs
    1. `catkin_prepare_release` to bump the version number and tag the source with it (with `--bump {major|minor|patch}` to choose which version part to increase)
1. __Invoke bloom through the release wizard__ (which builds the respective Debian control file etc)
    1. Goto to https://lcas.github.io/rosdistro/, choose the distribution to release to, enter the name of your repository (auto-completes valid names) and hit release (please leave the answer to the question _"Which part of the version string to bump in upstream repository?"_ at its default, as you have already prepared your upstream repo in step 1.
    2. You can _alternatively_ run `bloom_release` yourself, see below.

The release wizard at https://lcas.github.io/rosdistro/ _can_ also to the first step for you, but only if the system user has write access to _your_ repository. If it has (e.g. because your repo is in the LCAS organisation), then the process can be done entirely through the release wizard, by changing the option to _"Which part of the version string to bump in upstream repository?"_ to what you want it to be.

---

## Releasing to the L-CAS Build Farm (Manual, deprecated)

__Better follow the guide above and ignore this part__

1. Make sure you have configured your system to use the L-CAS ROS index (see [above](#one-time-setup-on-your-computer-for-your-account)).
1. simply follow this [simple guide](http://wiki.ros.org/bloom/Tutorials/ReleaseCatkinPackage#bloom.2BAC8-Tutorials.2BAC8-PrepareUpstream.Preparing_the_Upstream_Repository) to prepare your upstream repository. Usually this involved the following steps:
  1. `catkin_generate_changelog` to generate Debian Changelogs from `git log`
  1. `git commit -a -m "updated Changelogs"` to commit the new logs
  1. `catkin_prepare_release` to bump the version number and tag the source with it (with `--bump {major|minor|patch}` to choose which version part to increase)
1. run `bloom-release` as described [here](http://wiki.ros.org/bloom/Tutorials/ReleaseCatkinPackage#Release_the_catkin_Package), usually something like this: `bloom-release mongodb_store -t kinetic -r kinetic` with `kinetic` replaced by `indigo` where needed and `mongodb_store` replaces with the name of your repository as configured in https://github.com/lcas/rosdistro

## Release to the official ROS rosdistro

__Disclaimer: Usually you don't do this, but the software management team will release version that are considered stable to the official repos__

Same steps as above, but the `bloom-release` command needs another environment variable to be defined: 

```
ROSDISTRO_INDEX_URL=https://raw.github.com/ros/rosdistro/master/index.yaml bloom-release mongodb_store -r indigo -t indigo
```
  