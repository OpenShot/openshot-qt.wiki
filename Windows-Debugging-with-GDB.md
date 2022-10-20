If you are experiencing a crash or freeze with OpenShot in Windows 10/11, the following step by step instructions will help you determine the cause of the crash. These instructions will display a stack trace of OpenShot's source code, at the location of the crash. This information can be extremely useful for our development team, and very useful to attach to bug reports (for a quicker resolution).

## Install the Latest Daily Build of OpenShot

Before attaching a debugger, please download the **latest & greatest** version of OpenShot: https://www.openshot.org/download#daily. Install this version of OpenShot to the default location: `C:\Program Files\OpenShot Video Editor\`.

## Install MSYS2 & Dependencies

The Windows version of OpenShot is compiled using an environment called MSYS2. In order to attach the GDB debugger to our executable, `openshot-qt.exe`, you must first install MSYS2. This step is only required once.

1. Download & Install MSYS2: http://www.msys2.org/
1. Run `MSYS2 MinGW64` terminal / command prompt (for example: `C:\msys64\msys2_shell.cmd`)
1. Update all packages (_Copy/Paste the following command_): `pacman -Syu`
1. Install GDB debugger (_Copy/Paste the following command_): `pacman -S --needed --disable-download-timeout mingw-w64-x86_64-toolchain`

## Launch OpenShot with GDB Debugger

1. Run `MSYS2 MinGW64` terminal / command prompt (for example: `C:\msys64\msys2_shell.cmd`)
1. Update the PATH (_Copy/Paste the following commands_):
```
export PATH="/c/Program Files/OpenShot Video Editor/lib:$PATH"
export PATH="/c/Program Files/OpenShot Video Editor/lib/PyQt5:$PATH"
```
6. Load OpenShot into the GDB debugger (_Copy/Paste the following commands_):
```
cd "/c/Program Files/OpenShot Video Editor/"
gdb openshot-qt.exe
```
7. Launch OpenShot from GDB prompt (_Copy/Paste the following command_):
```
run
```