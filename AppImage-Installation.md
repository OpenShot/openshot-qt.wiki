# AppImage Installation Guide

OpenShot is officially distributed on Linux as an **AppImage** (and also as a [PPA](https://www.openshot.org/ppa/)). This document will assist with downloading, installing, running, and uninstalling the OpenShot AppImage. The key idea of the AppImage format is one app = one file. Every AppImage contains an app and all the files the app needs to run. In other words, each AppImage has no dependencies other than what is included in the targeted base operating system(s). [Learn more](https://appimage.org/) about the AppImage project.

## 1. Download the AppImage

Grab the latest [daily build](https://www.openshot.org/download/#daily) from the official OpenShot website.

## 2. Set Permissions

Right click on the AppImage file, view the permissions, and mark it as **Executable**. Or open a terminal and type: 
```
$ chmod a+x OpenShot*.AppImage
```

## 3. Manually Launch

Right click on the AppImage file, and choose **Execute** or **Run**. Or open a terminal and type:
```
$ ./OpenShot*.AppImage
```

![AppImageLauncher-OpenShot](https://user-images.githubusercontent.com/5551883/204646089-86aa1ac4-2c50-43ab-9988-308b6d40af42.png)

![AppImage-Installed-OpenShot](https://user-images.githubusercontent.com/5551883/204646086-57d31f53-78ac-4676-8d89-7c9c74b836ea.png)


![AppImage-Uninstall-OpenShot-Prompt](https://user-images.githubusercontent.com/5551883/204646085-b976b877-6aac-4ff9-b978-609acf3da3b8.png)
![AppImage-Uninstall-OpenShot](https://user-images.githubusercontent.com/5551883/204646079-38d479c5-e53e-444d-9107-b74db4823641.png)