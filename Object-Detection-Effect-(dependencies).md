In order to use the new Object Detection video effect, it requires a few files that are not shipped with OpenShot. These files can be downloaded, and saved into your `C:\Users\USER\.openshot_qt\yolo\` folder. Be sure that you save them with the correct _file names_ (listed below):

 - **yolov3.cfg**: https://raw.githubusercontent.com/AlexeyAB/darknet/master/cfg/yolov3.cfg
 - **yolov3.weights**: https://pjreddie.com/media/files/yolov3.weights
 - **obj.names**: https://www.upwork.com/messages/att/1287872047601733632

You can also run these commands to download the files (on Linux):

```
wget -c https://raw.githubusercontent.com/AlexeyAB/darknet/master/cfg/yolov3.cfg -O ~/.openshot_qt/yolo/yolov3.cfg
wget -c https://pjreddie.com/media/files/yolov3.weights -O ~/.openshot_qt/yolo/yolov3.weights
wget -c https://raw.githubusercontent.com/pjreddie/darknet/master/data/coco.names -O ~/.openshot_qt/yolo/obj.names
```