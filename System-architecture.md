# System Architecture 
# **Architecture**
![architecture](https://user-images.githubusercontent.com/76094649/161427682-27f6d975-0bfb-46ff-abd3-b4d0d85317d1.png)

***

### **Python server receives image & detect dog and muzzle, classify fierce dog or not & sends it to application** <br/> 
## **Receive** 
> from Detection
* Detected dog and muzzle image 
> from Classify 
* classified dog image <br/>
## **Detect dog and muzzle, and classify fierce dog or not**
* Detect dog and muzzle using yolo
* When the dog is not on muzzle, then classify the dog is fierce dog on not
## **Send**
> to application
* Detected and classified dog image
* Message for each situation
* Display on application screen

***
# **Diagram**
## Activity Diagram
![activity_diagram](https://user-images.githubusercontent.com/76094649/161428105-2596c104-b494-44c4-8fbb-c7a9809c022b.PNG)

