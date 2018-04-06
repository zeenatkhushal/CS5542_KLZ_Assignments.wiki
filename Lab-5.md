# CS5542 - Assignment No 5<br>
# Due Date: 04-05-2018 <br>
# CNN, Inception Model, Flash Web Service for Own Dataset <br>
# @Authors: Sayed Khushal Shah & Zeenat Tariq<br>
## Code URL: [Source Code](https://drive.google.com/open?id=1xJeZBSKXWCgeshUTN1xaeVmCcjVqkBtV)  <br>
## Objective <br>
The main objective for LAB 3 was <br>
a. Implement CNN model for own Data set <br>
b. Implement Inception model for own Data set <br>
c. Implement Flask Web service for the above inception Model <br>

## Features <br>
Python, Tensorboard, Tensorflow, CNN, Inception Model and Flask  <br>
## Steps <br>
### Convolutional Neural Network <br>
#### Dataset & Explanation<br>
For the convolution model we have used Fashion-MNIST data set which includes different categories of shirts for example shirt can be in the form of t-shirt, red, blue, Long shirts, short shirts etc. The data set is in colored format. For running the model the data set was loaded in to the algorithm and Relu activation was applied along with softmax. The screenshots for the code and out of the model are attached below <br>

The below image is the screenshot of CNN model code done in Python and tensor flow <br><br>
![CNN Model Code](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/CNN%20Fashio_Dataset_Code.jpg)
<br><br>
The below image is the screenshot of Accuracy that is reported from CNN model <br><br>
![Accuracy](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/CNN_Accuracy.jpg)<br><br>
The below image is the screenshot of Tensorboard Distribution <br><br>
![TensorBoard Distribution](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/CNN_FashionDataset_Distribution.jpg)
<br><br>
The below image is the screenshot of Tensorboard Histogram<br><br>
![TensorBoard Histogram](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/CNN_FashionDataset_Histogram.jpg)
<br><br>
The below image is the screenshot of Tensorboard Scalars<br><br>
![TensorBoard Scalars](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/CNN_FashionDataset_Scalar.jpg)
<br><br>

### Inception Model <br>
#### Data set & Explanation<br>
The Data set is used for inception model is in three categories: <br>
Cat , Strawberries and Umbrellas <br>
The inception model is a tensor flow model and the main task is to do the prediction on the available data set. the data is first trained and tested after that accuracy is reported, graphs and label were generated. Then for the generated graphs tensorboard was executed and scalars, graphs and histograms were generated for trained and validated data model. <br><br>
The below image is the screenshot of Code of Inception model <br><br>
![Inception Model Code](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/Inception_Graphs_Code.jpg)<br><br>
The below image is the screenshot of Accuracy that is reported from Inception model <br><br>
![Inception Model Accuracy](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/Inception%20Tensorboard_accuracy.jpg)<br><br>
The below image is the screenshot of Tensorboard Distribution <br><br>
![Distribution](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/Inception%20Tensorboard_Ditribution.jpg)<br><br>
The below image is the screenshot of Tensorboard Cross Entropy<br><br>
![Cross Entropy](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/Inception%20Tensorboard_crossentropy.jpg)
<br><br>
The below image is the screenshot of Tensorboard Histograms<br><br>
![Historgrams](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/Inception%20Tensorboard_histogram1.jpg)<br><br>

The below image is the screenshot of Tensorboard Histograms2<br><br>
![Histograms](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/Inception%20Tensorboard_histogram2.jpg)
<br><br>
The below image is the screenshot of Tensorboard Final Ops<br><br>
![Final Operations](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/Inception%20Tensorboard_finalops.jpg) <br><br>

### Flask Web Service Prediction <br>
Flask is a micro web service framework and is used for the prediction of model using the graphs generated from the inception model. The data that will be used is pictures of cats, Strawberry and umbrellas. The labels generated are based on 3 categories for testing purpose and working of the system. <br><br>
The below image is the screen shot for Code of Labels and Graphs code for Flask <br><br>
![Flask Code to Load Customized Graphs](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/Flask%20Inception_Graphs_Code.jpg)
<br><br>
The below image is the screen shot for Flask Micro Web Service running <br><br>
![WebService](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/Flask_Service_Running.jpg)
<br><br>
The below image is the screen shot for Web page predictions done for each image separately <br><br>
![Image Prediction on Web](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%205/Documentation/Flask%20Image_Prediction.jpg)


### Configuration<br>
The data sets used are of two types. For CNN we used MNIST-Fashion dataset which consists of colored categories of shirts. Then for the inception model we used customized data for cats, Strawberries and Umbrella. The purpose of using these data sets is due to the fact that our project is a research project based on audio data set. Audio data set can not be visualized that is the reason we have used the above mentioned data sets. <br>

### Limitation
For CNN MNIST data set will be used, For inception model graphical data will be used, Flask version 0.12, and Gunicorn

### References
https://github.com/zalandoresearch/fashion-mnist/blob/master/README.md
<br><br>

