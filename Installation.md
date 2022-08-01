We strongly recommend that you run *EMBArk* inside a virtual machine, because this software is in alpha state and we cannot guarantee that *EMBArk* will not fail or causes loss of data or other malfunctions on your system.

## Prerequisites

EMBArk is using EMBA with a lot of other tools in the background. The needed system resources depend on the firmware you are going to analyse. Usually EMBArk runs quite smooth in the following environment:
* VMware running Kali Linux
* RAM: 8GB-32GB
* Processors: 4-12 CPUs
* Hard disk: 20GB-100GB(Rec.100+GB)
* Isolated or otherwise secure network(Rec.Virtual-Network)

## Automatic installation on Kali Linux

To install all necessary applications on the host for *EMBArk*, you only have to run the install script with root permissions. A first overview of the installation options is available when started without options:

`cd embark`\
`./installer.sh`
---
![install](static/images/install-02.png)
---
You can use the `-d` switch with the installer to run a typical installation with all needed dependencies. We We recommend using this for the initial installation.\
If you are running into issues with your installation you can try the `-r` switch. This reinstalls all the *EMBArk* dependencies, EMBA and the complete docker environment.


**The `-D` option is currently NOT supported**

If you would like to test *EMBArk* on a different system, please check the manual installation [instructions](https://github.com/e-m-b-a/embark/wiki/Build-embark).

## Updating EMBA

EMBA is integrated as a submodule into EMBArk and must be controlled separately. 
`sudo git submodule update --remote --merge` to pull overwrite local changes and update to EMBA:main

## Developer Installation

You may use `-F` to install Embark for easy use as a Developer. \
This installs dependencies only and lets you run the Django Embark Web-server directly on your host machine while isolating EMBA properly from your host. \
To learn [more](./Development/Overview)