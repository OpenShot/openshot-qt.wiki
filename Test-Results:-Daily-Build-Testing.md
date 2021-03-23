# Current Release Blockers
 - :heavy_check_mark: ~~[Alpha detection in videos is broken (due to premultiply alpha optimization)](https://github.com/OpenShot/libopenshot/pull/609)~~ 
 - :heavy_check_mark: ~~[Emoji / SVG files are blurry, not being scaled/rasterized to screen size](https://github.com/OpenShot/libopenshot/pull/622)~~
 - :heavy_check_mark: ~~[Upgrading from current stable build, displays Captions Editor dock](https://github.com/OpenShot/openshot-qt/pull/4012)~~
 - :heavy_check_mark: ~~[Need to include current build info on launch (from distributed builders), such as build URL, name, date time released, openshot-qt, libopenshot and libopenshot-audio SHAs, CI pipeline, etc...](https://github.com/OpenShot/openshot-qt/pull/3993)~~
 - :heavy_check_mark: ~~[libopenshot is stuttering due to our Clip-Refactor branch a while ago](https://github.com/OpenShot/libopenshot/pull/638)~~
 - :heavy_check_mark: ~~[Effect icons need updating (replace with new logo)](https://github.com/OpenShot/openshot-qt/pull/4012)~~
 - Updated translations and credits files


# Daily Build Testing Plan
## Daily Build 6982
### Windows

20210319 - Microsoft Windows [Version 10.0.19042.867]

- [2.4] Transition is automatically created, but the fade between clips does not work.
- [4.3] Chroma Key effect works but is not as effective as the Stable version.
- *Note* - Choppy preview while editing even when using the same frame rate
- *Note* - Unless a clip is selected, using the arrow keys moves the timeline to the left or right
- *Note* - Cache does not stay configured.  I had to toggle it from Disk to Memory in Preferences
- *Note* - Snapping is not as accurate as the Stable version unless you Zoom In (Zoom at 5 to 15 seconds is not accurate, but zoom at 1 to 3 seconds works)


### macos


## Daily Build 6425
### Windows

Pending...

### macOS

20210126 - macOS Catalina

- [1.5 ] OpenShot crashed when previewing MP4.
- [2.11] ⌃+⇳ and ⌘+⇳ do not change the Zoom level.
- [4.3 ] Color picker does not allow selection outside Select a Color window.
- [7.3 ] Basic editor window stays on top prohibiting easy access to Inkscape.
- *Note* - Cannot permanently turn off the option for "Auto-Transform Selection" in Preferences.
- *Note* - Arrow keys will not move the playhead, but ⌘+Arrow Keys will move playhead to markers/keyframes.
- *Note* - Remapping the Next Frame and Previous Frame keyboard shortcuts will move the playhead on the timeline.

20210126 - macOS Big Sur

- [1.5 ] OpenShot crashed when previewing PNG, WAV, and MP4 clips.
- [2.11] ⌃+⇳ and ⌘+⇳ do not change the Zoom level.
- [4.3 ] Color picker does not allow selection outside Select a Color window.
- [7.3 ] Basic editor window stays on top prohibiting easy access to Inkscape.
- *Note* - Cannot permanently turn off the option for "Auto-Transform Selection" in Preferences.
- *Note* - Once OpenShot crashes when loading an image sequence, it will not open the image sequence again without full uninstall.
- *Note* - Arrow keys will not move the playhead, but ⌘+Arrow Keys will move playhead to markers/keyframes.
- *Note* - Remapping the Next Frame and Previous Frame keyboard shortcuts will more the playhead on the timeline.

### Linux

Pending...