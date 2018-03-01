# CS5542 - Assignment # 2 - Due Date : 02/14/2018 at 11:59PM

## Video Annotation, Image Classification
## @Authors: Tariq, Zeenat && Shah, Sayed Khushal
Video Annotation:  [Source Code](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/tree/master/Lab%202/Source/Video%20Annotation/Source)<br>
Image Classification: [Source Code](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/tree/master/Lab%202/Source/Image%20Classification)<br>
### Objectives<br>
The main objectives for Lab Assignment 2 are:
1. To build simple application to give the summary of a video by using Clarifai API. Use the OpenIMAJ Library to the key frame images from the clarifai API. <br>
2. Classify the images collected from videos by using the Naïve Bayes, Random Forest and Decision Trees Algorithm. <br>
3. Compare the accuracy of all algorithms. <br>
### Features<br>
Clarify API, Java, IntelliJ, Spark, Scala. <br>
### Steps <br>
### Video Annotation <br>
1. Key Frame Images <br>
The OpenIMAJ library was used to generate frames and mainframes of the videos given in the link below.  <br>
Video 1 Link: <br>
[Video 1](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Source/Video%20Annotation/Source/input/Video1.mp4)<br>
Video 2 Link:<br>
[Video 2](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Source/Video%20Annotation/Source/input/Video2.mp4)<br>
Video 3 Link:<br>
[Video 3](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Source/Video%20Annotation/Source/input/Video3.mp4) <br>
The below images show the code snippet and execution results for key frames generated for all the videos.The summary of image annotation has been built for all 3 videos. <br>

#### Video 1:<br>
#### Code Snippet <br>
![Video 1 code](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Source/Video%20Annotation/Documentation/Video1_Code_Generate.png)<br>
#### Results:<br>
![Video 1 Output](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Source/Video%20Annotation/Documentation/Video1_output)
#### Summary: <br>
![Video Summary](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Source/Video%20Annotation/Documentation/Video1_Generated_Summary.png)
#### Video 2: <br>
#### Code Snippet: <br>
![Video 2 Code ](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Source/Video%20Annotation/Documentation/Video2_code_Keyframes.png)<br><br>
#### Results:<br>
![Video 2 Results](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Source/Video%20Annotation/Documentation/Video2_output.png)<br>
#### Summary: <br>
![Video 2 Summary](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Source/Video%20Annotation/Documentation/Video2_Summary_code.png)<br>
#### Video 3:
#### Code Snippet:<br>
 ![Video 3 ](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Source/Video%20Annotation/Documentation/Video3_code.png) <br>
#### Results: <br>
![Video 3 Output](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Source/Video%20Annotation/Documentation/Video3_Output.png)<br>
#### Summary: <br>
![Video 3 Summary](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Source/Video%20Annotation/Documentation/Video3_Summary_Code.png)

## Image Classification
The images of fruits are taken as a data set for the classification. The images classified are based on two types of sets that are testing set and training set. The data set for training was 70% and 30% of data was set for testing set. The classification of images was based on Decision Tree Algorithm, Naïve Bayes Algorithm and Random Forest Algorithm <br>
### Decision Tree Algorithm <br>
Code: <br><br>
![Code Snippet](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Documentation/Decision_Tree_code.png)<br><br>
Execution: <br>
![Result](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Documentation/Decision_Tree.png)<br><br>
### Naïve Bayes Algorithm <br>
Code: <br>
![Code Snippet](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Documentation/naiveBayes_code.png)<br><br>
Execution: <br><br>
![Result](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Documentation/Output_Naivebase_decisionTree.png)<br><br>
### Random Forest Algorithm <br>
Code: <br>
![Code Snippet](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Documentation/Code_Random_Forest.png)<br><br>
Execution: <br><br>
![Result](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%202/Documentation/Random_Forest.png)<br><br>
### Comparison
The accuracy obtained in Decision Algorithm and Naive Bayes was 0.68. The same parameters were taken using Random Forest Algorithm and 0.72 accuracy was achieved. 
### Configuration <br>
1.  An API key was generated using Clarifai API for annotation. <br>
2.  Scala 2.11.8 and Java Development Kit(JDK)1.8.0 were configured for Spark. <br>
### Limitations <br>
Version compatibility required for Scala 2.11.8 and JDK 1.8.
<br>
### References
https://clarifai.com/api <br>
https://umkc.app.box.com/s/xdf9p87cuuwxxy3ajt3gzog2mcbe3l50


