# Welcome to OpenShot Video Editor v2.6.0!

<h2>There are many new features in OpenShot v2.6.0.  This page documents the instructions on using them and answers many of the questions we receive.<br>
<br>This is a Work in Progress!</h2>

### Highlights (TL;DR)

* New Computer Vision and AI effects (motion tracking, object detection, stabilization)
* Audio Effects (compressor, expander, distortion, delay, echo, noise, EQ, robot, whisper)
* New Zoom Slider widget (a simple way to navigate around the timeline)
* New Transform Tool (resize, rotate, move, origin point, shear, scale, zoom in/out)
* Improved Snapping (while positioning, trimming, playhead)
* New Caption video effect (rasterize captions on top of a video)
* Audio Bug Fixes (more crackling/popping fixes)
* FFmpeg 4 Support, Updated Blender Support, WebEngine + WebKit support
* Parental keyframes (parent clips and keyframes)
* Improved performance & stability (while rendering, ruler drawing, timeline zooming)

## New AI & Computer Vision Effects in OpenShot v2.6.0

One of the most exciting new features to land in OpenShot is our new AI and Computer Vision effects. This page will be a living document, where we can collect useful information about how to best use these effects, and how these effects work.

### Stabilization 
Provides a simple way to calculate camera shake/motion, and completely eliminate it. This might be one of the most requested features ever, and I’m very proud that it’s now included!

**Initialization Parameters**
 - Smoothing Window: 

### Tracker
Allows you to draw a box around any element in the video, and we continue to track the coordinates of that object throughout each frame. Once calculated, we store/cache the motion and coordinates for super fast real-time video previews. This motion data can then be used in our animation system, attaching another clip to those coordinates.

**Initialization Parameters**
 - Region: A rectangle section of a video to use for motion tracking (i.e. draw a box around the thing you want to track)
 - Tracker Type: These are different algorithms used by the motion tracking. 
    - KCF (recommended)
    - MIL
    - BOOSTING
    - TLD
    - MEDIANFLOW
    - MOSSE
    - CSRT

### Object Detection
Identifies all objects in a scene, and allows you to draw boxes around certain types of objects (i.e. identify all the people in this scene, or identify all the cars in a scene), or add text labels above each object. You can also use this data in our animation system, attaching a clip to all objects of a certain type. This effect is still in beta (and requires [downloading a few extra files](https://github.com/OpenShot/openshot-qt/wiki/Object-Detection-Effect-(dependencies)), for the AI model), but I went ahead and included it for your enjoyment. 

**Initialization Parameters**
 - Model Weights: 
 - Model Config: 
 - Class Names: 
 - Processing Device: 
   - CPU
   - GPU

## New Effects, Improvements and Bug Fixes

### Main Window
* Menu Bar
    * File Menu, Recent Projects, Clear Recent Projects -- Select this option to clear the Recent Projects list.
    * View, Docks - Select the docks you wish to open or close in the Main window.

***
### Preferences Window
* General Tab
    * Auto-Transform Selection -- Uncheck this box if you do not want the Transform tool activated every time you select a clip.
* Keyboard Shortcuts
    * Duplicate Title -- `Ctrl+Shift+C`
    * Edit Title -- <*blank*>
    * Slice Selected: Keep Both Sides -- `s`
    * Slice Selected: Keep Left Side -- `d`
    * Slice Selected: Keep Right Side -- `a`
    * Toggle Razor -- `R`

***
### User Interface
* Zoom Slider -- A simple way to navigate around the timeline.
* Transform Tool -- A tool to resize, rotate, move, origin point, shear, scale, zoom in/out your clip.
* Improved Snapping (while positioning, trimming, playhead)
* Parental keyframes (parent clips and keyframes)


***
### Effects Tab
Audio Effects
* Compressor -- reduce the volume of loud sounds or amplify quiet sounds
* Delay -- adjust the synchronism between the audio and video track
* Distortion -- alter the audio by clipping the signal
* Echo -- a reflection of sound with a delay after the direct sound
* Expander -- louder parts of audio becomes relatively louder and quieter parts becomes quieter
* Noise -- random signal having equal intensity at different frequencies
* Parametric EQ -- filter that allows you to adjust the volume level of a frequency in the audio track
* Robotization -- transform the voice present in an audio track into a robotic voice effect
* Whisperization -- transform the voice present in an audio track into a whispering voice effect


Video Effects
* Caption -- (See below)
* Stabilizer -- Stabilization provides a simple way to calculate camera shake/motion and eliminate it. This might be one of the most requested features ever, and I’m very proud that it’s now included!
* Tracker -- Tracker allows you to draw a box around any element in the video, and we continue to track the coordinates of that object throughout each frame. Once calculated, we store/cache the motion and coordinates for super fast real-time video previews. This motion data can then be used in our animation system, attaching another clip to those coordinates.
* Object Detector -- Object Detection identifies all objects in a scene and allows you to draw boxes around certain types of objects (i.e., identify all the people in this scene, or identify all the cars in a scene), or add text labels above each object. You can also use this data in our animation system, attaching a clip to all objects of a certain type. This effect is still in beta (and requires downloading a few extra files for the AI model), but I went ahead and included it for your enjoyment. 

***
### Emojis Tab
We have added nearly 1000 emojis from the great OpenMoji project. These are integrated into OpenShot and are super useful when learning and experimenting with a video editor for the first time. They can be used for simple animations, overlays and to add color and interest to various video editing projects. 

***
### Captions Tab
We have added a new Caption effect, which can rasterize/render text onto your video in a prevalent format (VTT/SubRip). Once you copy/paste the subtitles into OpenShot, you can quickly adjust the font, colors, borders, background, margins, positioning, size, and even add a simple fade in/out animation. You can add text to your entire video with a few clicks and encode it into your final video export. You can also manually insert text at any playhead position, which makes inserting text very simple, even if you aren’t starting with a captions file. 

***
### Properties Table
The following properties: `Crop Height`, `Crop Width`, `Crop_X`, and `Crop_Y`, are removed from the Properties Table.  Use the Crop effect to adjust the Bottom, Left, Right, and Top sides of your image or video.

***
### Bug Fixes and Feature Enhancements
* Ability to Import *.osp Projects as Clips
* WebEngine & WebKit Support
* FFmpeg 4 Support
* Faster timeline ruler rendering / more precision / super zoom!
* Rotation improvements and EXIF metadata support
* Updated Blender support
* Faster file importing
* Faster Displaying Waveform
* New Export Formats supported
    * MKV (h.265)
    * MOV (mpeg2)
* [BETA] Windows Support for QSV Exporting
* FIXED: Incorrect PTS (blank first frame)
* FIXED: More audio pops & crackles
* FIXED: Audio division across frames
* FIXED: Improved video caching
* FIXED: Improved alpha video support
* FIXED: Title editor font size fixes
* FIXED: stdout/stderr redirection