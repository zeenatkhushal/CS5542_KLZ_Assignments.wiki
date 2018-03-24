# CS5542 - Assignment No 4<br>
# Due Date: 03-23-2018 <br>
# Linear Regression, Training Cost, Cross Validation, Softmax Classification, Visualization <br>
# @Authors: Sayed Khushal Shah & Zeenat Tariq<br>
## Code URL: https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/tree/master/Lab%204/Source <br>
## Objective <br>
The main objective for LAB 3 was <br>
a. Implement linear regression for your project dataset <br>
b. Plot training cost using Matplotlib in python. <br>
c. Implement cross - validation (Optional) <br>
d. Implement SoftMax Classification for your project Dataset. Report accuracy. <br>
e. Visualizations (Tensor Board): training and testing both. <br>

## Features <br>
Python, Tensorboard, Tensorflow  <br>

## Steps <br>
### Linear Regression <br>
#### Dataset <br>
The data set used is based on csv useful for rental or sales classifieds, the data which has different categories such as “price”, “lot size”, “location” etc, the link to the housing dataset is given below:<br>
[Dataset](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Source/Linear%20Regression/Housing.csv)<br>

### Steps of Execution for Linear Regression Model
The program takes a csv files as an input which has different attributes such as Price, location etc. Then selects price and plot size from the data and train the data according to the attributes selected and calculates the costs. The program trains and tests the data and generates the Linear Regression plots based on the cost of the algorithm and finally plots the scatter dots on the graph and constructs the linear Regression Line for the scatter dots plotted using the Linear Regression function. The first graph generated is for original data generated and the second graph is for the tested data generated from the program that is executed. <br>
The below image show the screen shot of the code for Linear Regression <br><br>
![Linear Regression Code](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Documentation/Lab4_Linear_Code.png) <br>
The below image show the screen shot of the Original data plotted on graph<br>
![Original Data Graph](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Documentation/Lab4_Linear_OrignalData.png)
<br><br>
The below image show the screen shot of the tested data plotted on graph<br>
![Tested Data](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Documentation/Lab4_Linear_Testing%20Data.png)
 <br><br>
The below image show the screen shot of the Scatter points and Linear Regression Line plotted on graph<br>
![Scatter Graph & Linear Regression Line](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Documentation/Lab4_Linear_ScatterGraph.png)
<br><br>
### Softmax Classification <br>
#### Dataset <br>
The data set used is based on fashion data extracted from fashion-MNIST dataset from the “Zalando’s article”. The dataset consists of different catagories of tshits, shirts etc and also for men and women catagories. The Link to the data set is attached below::<br>
[Dataset for SoftMax](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/tree/master/Lab%204/Source/SoftMax/fashion)<br>

### Steps of Execution for Softmax Classification
In this program, the data that is used for softmax classification is fashion-MNIST data set. The program takes the data as an input and extract the features of the data. After feature extraction the program trains the data and pass on the trained features to the tensorflow environment by creating a tensorflow session. The tensorboard histograms, scalars and graphs are then generated from the program. After successful training, testing is done for the purpose of accuracy. The program gives us the accuracy for the dataset that was trained previously for the trained model. 
The below image show the screen shot of the training code<br>
![Training Model](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Documentation/Lab4_SoftMax_Code_train.png)
<br><br>
The below image show the screen shot of the testing code <br>
![Testing Model](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Documentation/Lab4_Softmax_Code_Test.png)
<br><br>
The below image show the screen shot of the Accuracy generated <br>
![Reporting Accuracy](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Documentation/Lab4_Softmax_Accuracy.png)
<br><br>
The below image show the screen shot of the tensorbaord Scalars<br>
![Scalars TensorBoard](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Documentation/Lab4_Softmax_Scalars.png)
<br><br>
The below image show the screen shot of the Tensorboard histogram bias<br>
![Tensorboard BIAS](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Documentation/Lab4_Softmax_Histogram_Bias.png)
<br><br>
The below image show the screen shot of the Tensorboard histogram Cross Entropy<br>
![Cross Entropy TensorBoard](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Documentation/Lab4_Softmax_hisogram_cross_hist.png)
<br><br>
The below image show the screen shot of the Tensorboard histogram MaxWeights<br>
![TensorBoard Maximum Weight](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Documentation/Lab4_Softmax_histogram_maxweight.png)
<br><br>
The below image show the screen shot of the Tensorboard histogram Weight<br>
![Tensorboard Softmax Weight](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%204/Documentation/Lab4_Softmax_Histogram_weights.png)
<br><br>

### Configuration<br>
For this LAB we had to follow our In class programs that were shared during the Lab tutorials. The Linear Regression manual data was plotted on the graphs and Linear Regression was performed while for the Lab we have to take the data from CSV file and filter for the labels that were required and finally applied Linear regression and plotted the result. While for Softmax the code that was shared during the In class programming session have to be changed for our data for which we used Fashion-MNIST data and report the accuracy which was done successfully.

### Limitation
For Linear Regression the only limitation was matplotlib library has to be installed which for softmax the virtual environment does not work and tensorflow 1.0.0 has good result while the latest 1.0.6 was giving some output errors.

### References
https://github.com/zalandoresearch/fashion-mnist/blob/master/README.md
<br><br>

