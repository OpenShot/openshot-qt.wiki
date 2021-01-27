# Current Release Blockers
 - :heavy_check_mark: ~~Alpha detection in videos is broken (due to premultiply alpha optimization)~~
 - Emoji / SVG files are blurry, not being scaled/rasterized to screen size
 - Upgrading from current stable build, displays Captions Editor dock
 - Need to include current build info on launch (from distributed builders), such as build URL, name, date time released, openshot-qt, libopenshot and libopenshot-audio SHAs, CI pipeline, etc...

# Daily Build Testing Plan
## Daily Build 6425
### Windows
Pending...

### macOS
20210126 - SLC

1.1 - I was not able to drag-and-drop an image sequence at the same time as the other media files.

1.3 - Import File caused OpenShot to crash if I imported an image sequence when other media were already imported or if an image sequence was imported and I tried to import other media.

1.5 - I was not able to preview an image, OpenShot froze with the spinning color wheel.

### Linux
Pending...