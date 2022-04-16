# Resnet50
![resnet50](https://user-images.githubusercontent.com/76094649/163580481-e3159abc-76f0-4f8d-baa7-c57cfd718943.PNG)


It is the most basic structure of resnet, a resisual block, and is mainly called a botleneck architecture in the paper. For each resisual function, it is implemented in three layer stacks.

reference : [https://jisuhan.tistory.com/71#Motivation](https://jisuhan.tistory.com/71#Motivation)

# Resnet50 layer
![resnet50layer](https://user-images.githubusercontent.com/76094649/163580870-6a6fb6be-de7f-4356-b229-70f00f96221a.PNG)
It has a total of 50 layers and specifies that [] in each conv chunk is a residual block. That is, it may be seen that the resnet50 undergoes a process in which different residual block forms are repeatedly learned for each layer

# Performance
![performance](https://user-images.githubusercontent.com/76094649/163581116-88063ebd-31e9-49b2-8f2e-0caf5f9fa77a.PNG)

