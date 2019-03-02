Some Windows users experience issues when launching OpenShot Video Editor, specifically an error dialog which contains the title, **cx_Freeze: Python error in main script**. This almost always indicates that a required DLL needed by OpenShot is missing. 

OpenShot is compatible with Windows 7, 8, and 10 (but not Windows XP). We also support both 32-bit and 64-bit versions of Windows (you can find both downloads on the [Windows download](https://www.openshot.org/download/) page). So, I would encourage you to first make sure you have installed the correct version of OpenShot (64-bit vs 32-bit) for your version of Windows.

![cx_Freeze error](https://s3.amazonaws.com/releases.openshot.org/wiki/cx_Freeze.png)

## Step 1: Windows Update

First, I highly recommend you install any Windows Updates that are pending. Especially any updates related to Microsoft Visual C++ Redistributable packages. Restart your computer, and re-test OpenShot. If OpenShot still fails to launch, please continue this guide.

## Step 2: Microsoft Visual C++ Redistributable

Next, we need to verify that the following Microsoft Visual C++ Redistributable package is installed: `C:\Windows\System32\msvcrt.dll`. You can download and install this for either [32-bit](https://www.microsoft.com/en-us/download/details.aspx?id=5555) or [64-bit](https://www.microsoft.com/en-us/download/details.aspx?id=14632) versions of Windows. Once you have installed this, restart your computer, and re-test OpenShot. If OpenShot still fails to launch, please continue this guide.

## Step 3: Disable Anti-Virus Software (temporarily)

Next, we need to make sure your virus scanner / Windows defender is not blocking the installation of certain DLLs installed by OpenShot, or blocking certain DLLs from executing when launching OpenShot. Carefully disable your real-time virus scanning **temporarily**, re-install OpenShot, and attempt to launch OpenShot again. If this works, then you likely need to add some rules to your virus scanner to ignore OpenShot files. Re-enable your virus scanner. If this step doesn't help, please continue this guide.

## Step 4: Dependency Walker

Finally, this is going to take some troubleshooting to determine which DLL file is missing from your computer. Before we continue, you will need a program called [Dependency Walker](http://www.dependencywalker.com/). It is a free download, so please take a moment and install the appropriate version for your version of Windows.

![Dependency Walker Screenshot](http://www.dependencywalker.com/snapshot.png)

 1. Install Dependency Walker
 1. Launch Dependency Walker
 1. Drag the following files into Dependency Walker, one at a time, and wait for them to load:
    * C:\Program Files\OpenShot Video Editor\launch.exe
    * C:\Program Files\OpenShot Video Editor\libopenshot.dll
    * C:\Program Files\OpenShot Video Editor\libopenshot-audio.dll
    * C:\Program Files\OpenShot Video Editor\Qt5Gui.dll
    * C:\Program Files\OpenShot Video Editor\avcodec-57.dll
 1. Look for any missing DLLs. You can collapse the list of dependencies found using the [-] and [+] icons. Look at each of the above files, and scan over any missing dependencies. Sometimes false positives are listed, so be patient and scan the entire list.
 1. If you think you have found the missing DLL, be very careful, and Google ways to restore that file, or re-install that file from a safe destination (i.e. Windows Update, Microsoft.com, or other reliable site). Don't use a random DLL download website.

## Step 5: Create New Windows User

Still no luck? My final recommendation is to create a new Windows users called "OpenShot User", and login to that Windows account/profile. Re-install OpenShot as this new user, and attempt to launch OpenShot. If this successfully launches, then most likely your other user has something corrupted in their profile.

## Share Your Feedback

If you successfully replace a missing file, or find a work-around to successfully launch OpenShot, please let me know what steps worked for you (so I can better improve the OpenShot installer and improve this Wiki guide): jonathan@openshot.org.