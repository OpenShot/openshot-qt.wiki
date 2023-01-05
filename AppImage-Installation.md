# AppImage Installation Guide

OpenShot is officially distributed on Linux as an **AppImage** (and also as a [PPA](https://www.openshot.org/ppa/)). This document will assist with downloading, installing, running, and uninstalling the OpenShot AppImage. 

The key idea of the AppImage format is _one app = one file_. Every AppImage contains an app and all the files the app needs to run. In other words, each AppImage has no dependencies other than what is included in the targeted base operating system(s). [Learn more](https://appimage.org/) about the AppImage project.

## Download the AppImage

Grab the [latest build](https://www.openshot.org/download/#daily) from the official OpenShot website.

![Download-OpenShot-Arrows](https://user-images.githubusercontent.com/5551883/204656251-f79f1f5d-35a3-4a60-9208-9352519e42c5.png)

## Set Permissions
Right click on the AppImage file, view the permissions, and mark it as **Executable**.

![linux-appimage-permissions](https://user-images.githubusercontent.com/5551883/204652076-19a56dd7-5c3d-46fb-87ba-510bc52d7fb8.jpg)

Or open a terminal and type: 
```
$ chmod a+x OpenShot*.AppImage
```

## Manually Launch

Right click on the AppImage file, and choose **Execute** or **Run**. Or open a terminal and type:
```
$ ./OpenShot*.AppImage
```

## If Unable to Launch AppImage
Please verify that the `libfuse2` library is installed, which is required to mount and read an AppImage. On newer versions of Ubuntu (i.e. 22.04+), libfuse2 is not installed by default.

```
sudo apt install libfuse2
```

## Install Launcher

If you plan on using OpenShot often, you will probably want an integrated launcher for our AppImage. We recommend using [AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher), which is the officially supported way to launch (and manage) AppImage files on your Linux desktop. If you are on a Debian-based distro (Ubuntu, Mint, etc...), there is an official [AppImageLauncher PPA](https://launchpad.net/~appimagelauncher-team/+archive/ubuntu/stable):
```
sudo add-apt-repository ppa:appimagelauncher-team/stable
sudo apt update
sudo apt install appimagelauncher
```

Once AppImageLauncher is installed, it will now assist you when launching an AppImage. You will receive this prompt on first launch of the OpenShot*.AppImage. Click the **Integrate and Run** button to install a launcher (*.desktop) on your Linux desktop for future use. Or click "Run Once" to launch the AppImage without installing a launcher.

<img src="https://user-images.githubusercontent.com/5551883/204646089-86aa1ac4-2c50-43ab-9988-308b6d40af42.png" alt="alt text" width="25%">

## Launch OpenShot AppImage (after install)

Search your installed applications on your Linux distro, and you should see **OpenShot Video Editor** in the list of applications, with the OpenShot icon.

<img src="https://user-images.githubusercontent.com/5551883/204646086-57d31f53-78ac-4676-8d89-7c9c74b836ea.png" alt="alt text" width="100%">

## Uninstall OpenShot AppImage

If you would like to remove the installed OpenShot AppImage from your Linux desktop, simply right click on OpenShot in your distros launcher, and choose "Remove AppImage from System". This option is provided by the AppImageLauncher mentioned previously in this guide.

<img src="https://user-images.githubusercontent.com/5551883/204646079-38d479c5-e53e-444d-9107-b74db4823641.png" alt="alt text" width="100%">

Once you click "Remove AppImage from System", it will display the following confirmation. Note: Only "installed" AppImage applications can be removed using this method. If you are not using AppImageLauncher, and/or did not choose to install the AppImage, you can simply delete the AppImage file.

<img src="https://user-images.githubusercontent.com/5551883/204646085-b976b877-6aac-4ff9-b978-609acf3da3b8.png" alt="alt text" width="25%">