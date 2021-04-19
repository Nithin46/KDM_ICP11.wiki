### A. Description About the ICP:
This ICP is all about the implementation of the basic CNN model using different hyperparameters.

### B. Objective:
The main objective of this assignment is to implement a CNN model with a different data set and find the accuracy of it.

### C. Design Implementation:
First, I'm importing all the required libraries to build the model.

![](https://github.com/Nithin46/KDM_ICP11/blob/main/Documents/1.png)

I have used the CIFAR-10 (Canadian Institute For Advanced Research) Dataset for this assignment. The dataset consists of 60,000 32 x 32 color images in 10 classes, with 6,000 images per class. There are 50,000 training images and 10,000 test images. These images are taken in varying lighting conditions and at different angles, and since these are colored images, and we will see that there are many variations in the color itself of similar objects.

Key things are:

* Images are colored in CIFAR-10
* Each image is 32 x 32 pixel

Then, I've loaded the dataset to Test and Train data. After that, performed normalization on the training & testing images.

![](https://github.com/Nithin46/KDM_ICP11/blob/main/Documents/2.png)

Now, I've updated the shape values to (32, 32, 3) according to the size of the images (colored) and displayed the shape of each training & Testing image, labels.

![](https://github.com/Nithin46/KDM_ICP11/blob/main/Documents/3.png)

To build a model, I have considered the below hyperparameters.

* **num_filters**- The number of filters is the number of neurons since each neuron performs a different convolution on the input to the layer (more precisely, the neurons' input weights form convolution kernels).
* **Dropout** - Dropouts are the regularization technique that is used to prevent overfitting in the model. Dropouts are added to randomly switching some percentage of neurons of the network. When the neurons are switched off the incoming and outgoing connection to those neurons is also switched off. This is done to enhance the learning of the model.
* **filter_size** - It refers to the dimensions of the filter/kernel in the ConvNet (3*3 is the currently most widely used filter size. This is because 3*3 is usually the smallest filter size to do image processing).
* **pool_size** - The size of the smaller matrix that will be overlaid upon the feature map. In this example, we will use a value of 2, which indicates that our pooling matrix will be a 2x2 matrix.

![](https://github.com/Nithin46/KDM_ICP11/blob/main/Documents/4.png)
![](https://github.com/Nithin46/KDM_ICP11/blob/main/Documents/5.png)
![](https://github.com/Nithin46/KDM_ICP11/blob/main/Documents/6.png)
![](https://github.com/Nithin46/KDM_ICP11/blob/main/Documents/7.png)

D. Video Link: 
E. Conclusion:
i. What you have learned from the ICP - In this ICP, I have learned how to build a basic CNN model and finding the Accuracy of the model.

ii. What challenges you have faced - I have not faced any major challenges while doing the assignment.