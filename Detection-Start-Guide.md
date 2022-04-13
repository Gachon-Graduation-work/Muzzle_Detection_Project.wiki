# Android Object Detection - OpenCV and YOLO

<img src = "https://user-images.githubusercontent.com/73570623/161543557-de9dfad3-a0d6-4194-92d8-fe7d4e36a396.png" width="200px">
<img src = "https://user-images.githubusercontent.com/73570623/163126557-ba0546ae-9c12-47f0-8c5a-119e0b01c775.png" width="200px">

Author: Matteo Medioli

YOLO: https://pjreddie.com/darknet/yolo/

## 1. Import OpenCV Module in AndroidStudio

```
1. Install Android Studio on your computer.
```
```
2. Prepare Android device to run application.
```
```
3. Dowload OpenCV SDK from here
```
https://sourceforge.net/projects/opencvlibrary/files/4.1.0/opencv-4.1.0-android-sdk.zip/download
```
4. Open Android Studio and import this project & build.
```
```
5. From AndroidStudio top-menù select New -> Import Module and select your path to OpenCV sdk folder (i.e /where_opencv_saved/OpenCV-android-sdk/sdk) and rename module as OpenCV.
```
```
6. After load OpenCV module, re-build project.
```

## 2. Add OpenCV dependecies to your application

After OpenCV module import:
```
1. From AndroidStudio top-menù select File -> Project Structure
```
```
2. Navigate to Dependencies and click on app. On the right panel there's a plus button + for add Dependency. Click on it and choose Module Dependecy.
```
```
3. Select OpenCV module loaded before.
```
```
4. Click Ok and Apply changes & Build project.
```

## 3. How detection works

### 1. Dog detection

**a) Load Network**
```
test
```
**b) Draw bounding-box and labelling**
```
test
```

### 2. Muzzle detection

**a) Load Network**
```
test
```
**b) Draw bounding-box and labelling**
```
test
```
## 4. How to detect properly