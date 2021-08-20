# Welcome to OpenShot Video Editor v2.6.0!

<h2>There are many new features in OpenShot v2.6.0.  This page documents the instructions on using them and answers many of the questions we receive.<br>
<br>This is a Work in Progress!</h2>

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

