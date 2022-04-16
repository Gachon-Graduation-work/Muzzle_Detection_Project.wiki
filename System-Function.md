## Detecting Dog & Muzzle

### YoloV3
<img src = "https://user-images.githubusercontent.com/73570623/161543557-de9dfad3-a0d6-4194-92d8-fe7d4e36a396.png" height="200px">
<img src = "https://user-images.githubusercontent.com/73570623/163126557-ba0546ae-9c12-47f0-8c5a-119e0b01c775.png" height="200px">


We used open source [YoloV3](https://pjreddie.com/darknet/yolo/) to implement dog and muzzle detection. Yolo is an object recognition model that is fast and has an existing dog class, so we decided to use it because it is suitable for our project.

The Detecting Dog & Muzzle function is performed through this process.
1. Use the dog class in yolo to detect the dog.
2. If there is a muzzle, draw a boundary box.
3. And write dog and muzzle information in the picture and send the image to the server.

![image](https://user-images.githubusercontent.com/73570623/161385612-66f33ca6-678e-46c3-a3a1-efdcdc62ec05.png)

OpenCV is used to retrieve and store photos.

## Fierce Dog Classification
### ResNET
In order to create a classification model for fierce dogs, we retrained resnet50. We thought Resnet was already a well-learned model. Therefore, we implemented the function by retraining only the fully connected layer among the three methods of transfer learning.  
![image](https://user-images.githubusercontent.com/73987361/161541848-ca4387ab-5e9a-4549-9462-f7b16f8ceb8b.png)
![image](https://user-images.githubusercontent.com/73570623/161386247-3c6e62f6-71bd-443c-8486-a48875445ea9.png)

We trained resnet using two classes, Fierce dog and Non fierce dog. And we were able to get a higher level of accuracy than when we were trained in six classes: five fierce dogs and non fierce dogs.

![image](https://user-images.githubusercontent.com/73570623/161386257-b39c4f2a-c5df-4530-b183-494b6b8c88de.png)

## Server

We implemented the server using Python socket programming. The server receives photos from the client and performs muzzle detection and dog classification functions. The stored image is then transmitted back to the client through socket communication. And it is displayed on Android through Image View.

![image](https://user-images.githubusercontent.com/73570623/161386428-5497e1b3-4762-4373-b751-2d8dc71ed918.png)

