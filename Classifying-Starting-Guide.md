# Classify whether the dog is fierce or not
<img src = https://user-images.githubusercontent.com/76094649/163581851-659ba42c-9999-4050-93a9-4a6264ea776f.png width=200 height=200> 
<img src = https://user-images.githubusercontent.com/76094649/163581982-f776aa3b-75d3-418a-a322-31e6f070767f.jpg width=550 height=250>

***
**1. To create a dog classification model, we re-trained resnet50 through transfer learning We thought Resnet was a well-learned model, so we thought it was possible just to re-learn a fully connected layer**

![strategy](https://user-images.githubusercontent.com/76094649/163582969-378d2e5a-29b3-4660-bc28-ccef964a86c2.PNG)</br>

**2. The following shows the code that Google Corab used to transfer the resnet50 and the resultant model saved as a pt file. We categorized the dogs with the saved model files**

![model_conv](https://user-images.githubusercontent.com/76094649/163583472-e45a7235-3866-4378-a253-5034259c5c9b.PNG)

![torch_save](https://user-images.githubusercontent.com/76094649/163583562-a9d21f9b-aeb2-41ab-a6ba-0cd57f033845.png)

**3. Five types of fierce dogs are combined to divide classes into fierce dogs and non-fierce dogs to check their accuracy**

![accuracy](https://user-images.githubusercontent.com/76094649/163583959-28f081ad-b64a-46b1-aba8-136089974291.PNG)

**4. We learned the model in the way we chose, and as a result, we found that they were good at judging whether or not they were fierce dogs, as shown in the pictures**

<img src = https://user-images.githubusercontent.com/76094649/163584124-262c524a-e5de-48b6-b71b-73663208c0cc.png width=300 height = 200>
<img src =https://user-images.githubusercontent.com/76094649/163584134-e017a1d7-7b3c-4a25-b7a6-c8193d41cbd1.png width=300 height = 200>

