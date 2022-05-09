# Function
![serverAPI](https://user-images.githubusercontent.com/76094649/167405115-98dab6e6-bc74-423b-a65b-9008316bd6b9.PNG)

## load_image()
![그림1](https://user-images.githubusercontent.com/76094649/167405660-dee62601-4499-4dfa-a7b6-18aa4e87e8f2.png)

**function to load image which comes from client and run YoloV3 network model and send it to post_process function.**
* parameter: path of image.
* return: information about input picture if it is dangerous or not.

## post_process() at yolo.py
![그림2](https://user-images.githubusercontent.com/76094649/167405752-b30fa20f-69c7-4d63-9feb-71332b9fde0f.png)

**function which finds dogs inside the picture using YoloV3 result, if there is dog, run load_image2 function to find if there is muzzle or not.**
* parameter: image, result of YoloV3 network model, confidence.
* return: result of all-processed image.

## load_image2()
![그림3](https://user-images.githubusercontent.com/76094649/167405958-f8b09b40-b9fc-484c-b0cc-4755ae79e882.png)

**function to find out if there is muzzle or not by using YoloV3 network model we made. if there is no muzzle then run load_image3 function to classify if dog is fierce dog or not.**
* parameter: path of image
* return: information about the dogs inside the image.

## post_process() at muzzle_yolo.py
![그림4](https://user-images.githubusercontent.com/76094649/167406094-62570d7a-915a-46df-9838-00cf8ab0962a.png)

**function which finds muzzle from dog images.**
* parameter: image of dog, result of YoloV3 network model we made, confidence.
* return: result of analysis of dog images.

## load_image3()
![그림5](https://user-images.githubusercontent.com/76094649/167406189-560c9f36-1dc4-4efb-bb65-4dfccf91c1d8.png)

**function to classify if input dog image is fierce dog or not by using ResNet model we made.
parameter: path of image of dog**
* parameter: path of image of dog
* return: result of classification of dog image.
