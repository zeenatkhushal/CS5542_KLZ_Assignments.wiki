# CS5542 - Assignment No 3<br>
# Due Date: 02-28-2018 <br>
# Fuzzy Classification, Object Detection, Android Application <br>
# @Authors: Sayed Khushal Shah & Zeenat Tariq<br>
## Code URL: [Source Code](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/tree/master/Lab%203/Source)<br>
## Objective <br>
The main objective for LAB 3 was <br>
1.To use the project data set for the image classification and object detection task. Handle Fuzzy Classification/object detection task with at least two algorithms (Decision Tree and Random Forest Tree). Also report the accuracy and confusion matrix obtained. <br>
2.Write an android application. <br>
a.Image classification/object detection using Clarifai API.<br>
b.Image classification (fuzzy) and object detection through the Spark API. <br>
## Features <br>
IntelliJ, Spark, Scala, Jdk, Android Studio <br>
## Steps <br>
### Image Classification <br>
#### 1. Input dataset <br>
The data set is a video about classification of fruits. The detailed accuracy of the objects was obtained by using SIFT. Fuzzy classification was used to classify the images. The link for the video is given below:<br>
[DataSet Video](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%203/Documentation/Spark%20Programming/Video.mkv)<br>
The below screenshots show the images used for detection. <br>
#### 2. Code Snippet <br>
The source code was executed using IntelliJ. Random forest algorithm and Decision Tree algorithm were used for the classification of images. Initially objection detection and feature extraction were executed to extract features from the video given. The accuracy and confusion matrix were obtained by executing the image classification source code. The below images show the code snippet for Decision Tree and Random Forest Algorithm. <br>
The code for the classification of images using Decision Tree Algorithm is given below: <br><br>
![Decision Tree Algorithm](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%203/Documentation/Spark%20Programming/Decision%20Tree%20Code.jpg)<br><br>
The code snippet for the classification of images using Random Forest Algorithm is given below: <br><br>
![Random Forest Algorithm](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%203/Documentation/Spark%20Programming/Random%20Forest%20Code.jpg)<br><br>
![Naive Bayes](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%203/Documentation/Spark%20Programming/Naive%20Bayes.jpg)
#### 3. Results <br><br>
#### Image Detection <br><br>
The below images with red lines show the detection of images while the program was executing. <br><br>
![Object Detection](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%203/Documentation/Spark%20Programming/Object%20Detection.jpg)<br><br>
#### Confusion Matrix and Accuracy using Decision Tree Algorithm <br><br>
Below are the images of result showing accuracy and confusion matrix obtained from Decision Tree algorithm and Random Forest algorithm. The accuracy obtained from decision tree algorithm is higher than the random forest algorithm. <br><br>
![Decision Tree Output](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%203/Documentation/Spark%20Programming/Decision%20Tree%20Ouput.jpg) <br><br>
![Random Forest Output](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%203/Documentation/Spark%20Programming/Random%20Forest%20Output.jpg)<br><br>
### Android Application <br>
#### Steps <br>
Clarifai code for Android platform was used to extract features and were sent to clarifai API for features classification and in returns clarifai API returns the labels. The below images show the code and the label output. <br><br>
![Clarifai Code](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%203/Documentation/Android%20Programming/Clarifai_API_code.png)<br><br>
![Clarifai Output](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%203/Documentation/Android%20Programming/Clrifai%20Android%20App.png)<br><br>
Android was used to create API for displaying the accuracy obtained from image classification. The below image shows the code and android application for fuzzy classification. 
![Fuzzy code](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%203/Documentation/Android%20Programming/Fuzzy_Android_Code.png)<br><br>
![Output](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%203/Documentation/Android%20Programming/Fuzzy%20App.png)<br><br>
### Configuration <br>
1.The intelliJ Integrated Development Environment was used to modify and execute the source code given in ICP exercise. <br>
2.Android Studio was used for the development of application <br>
3.API key was generated using Clarifai API. 
### Limitation <br>
The version of Scala was set to 2.11.8 and JDK 1.8 <br>
### References <br>
https://umkc.app.box.com/s/z815jj1an89h6fy9x8812webtkdomhnd
