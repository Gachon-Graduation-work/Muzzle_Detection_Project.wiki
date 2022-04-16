# Object Detection - OpenCV and YOLO

<img src = "https://user-images.githubusercontent.com/73570623/161543557-de9dfad3-a0d6-4194-92d8-fe7d4e36a396.png" height="200px">
<img src = "https://user-images.githubusercontent.com/73570623/163126557-ba0546ae-9c12-47f0-8c5a-119e0b01c775.png" height="200px">

Author: Matteo Medioli

YOLO: https://pjreddie.com/darknet/yolo/

## 1. How to use YOLO with Opencv
Let’s start by importing the libraries Opencv and numpy and then we load the algorythm.

We import the classes:
```python
import cv2
import numpy as np
```
We load the algorythm. The run the algorythm we need three files:

* **Weight file**: it’s the trained model, the core of the algorythm to detect the objects.

* **Cfg file**: it’s the configuration file, where there are all the settings of the algorythm.

* **Name files**: contains the name of the objects that the algorythm can detect.

reference : https://pysource.com/2019/06/27/yolo-object-detection-using-opencv-with-python/

## 2. How to detect Dog and Muzzle
```
1. Run python server
```
```
2. When a client takes a picture, the picture is sent to the server
```
```
3. Detect dogs and muzzles
```
```
3. Then, the photo with the bounding box will be returned to the client
```

<img src = "https://user-images.githubusercontent.com/73570623/163166939-3b8a0237-5074-4afa-abda-68a319594c27.png" width="600px">


