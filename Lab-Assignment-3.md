**Team ID -**

**Team Members**
* Rella Sirisha - 30
* Sai Sree Nikitha Pateel - 26
* Mutha,Naga Venkata Satya Pranoop - 23

### Introduction

This report is about Python and Deep Learning.

### Objective

The main aim of the lab work is to create exposure to the deep learning concepts 
* To implement Linear and Logistic Regression.
* Tuning Hyper parameters to improve the efficiency.
* Plot the graph on tensor board   
* Implementation of CNN and LSTM for text classification.
* Comparing the results of LSTM and CNN.

### **1.a.Linear Regression**

**Approach**: 

* Used imdb dataset.
* Created a sequential model.
* Used 'sigmoid' activation function.
* Optimizers = Adadelta , SGD
* Plot graph on Tensor Board

**Workflow:**

**Implementation of Linear Regression**
* Load the model
* Split the train and test data
* Build the sequential model.
* Fit the model plot the graph.
* Change the hyperparameters like learning rate, activation function, optimizer, batch size

**Output**

**Graph of Loss on TensorBoard**

**Learning Rate** - parameter to decide the weight of the network.
**Learning Rate = 0.01**

**Learning Rate = 10**

**Batch Size - Factor to decide the amount of training data to be used in an iteration.**

**Batchsize = 32**

**Batchsize = 1024**


***Optimizers  - To update the model in response to the output of the loss function.**

**Adam**

**SGD**

**Activation Function  - defines whether neurons must be active or not.**

**sigmoid**

**tanh**




### **2 Logistic Regression**


**Approach:** 
* Used heart data set.
* Created a sequential model.
* Used 'sigmoid' activation function.
* Optimizers = Adademax , SGD
* Plot graph on Tensor Board

**Workflow** 

* Load the model
* Split the train and test data
* Build the sequential model.
* Fit the model and plot the graph.
* Change the hyperparameters like learning rate, activation function, optimizer, batch size to improve the accuracy


**Output**
**Loss on Tensor Board**

**Accuracy** 

**Change in Hyperparameters to improve accuracy.**



### **3.Image classification with CNN model on Monkey species**

**Approach:**

* used monkey species data set
* created a sequential model and added convolution layer.
* fit the model and plot the accuracy and loss.

**Workflow**
* load monkey species data set.
* using imagedatagenerator create train and test generator.
* build the model and classify data using CNN Classification.
* plot accuracy and loss.

**Output**

**Accuracy and loss graph**


### **4. Implementation of text classification with CNN model**

**Approach**
Used movies dataset.
created a sequential model and added convolution layer.


**Workflow**
* load moviereviews data set.
* Tokenize the dataset.
* Add convolution layers - input layer, Dropout layer, Maxpool Layer, Dense layer - 256 feature maps, Dense layer with 1 feature map.
* Fit the model

**Output**
**Accuracy**

### **5. Implementation of text classification with LSTMmodel**

**Approach**

Used movies dataset.
created a sequential model and added LSTM layer.


**Workflow**
* load moviereviews data set.
* Tokenize the dataset.
* Add LSTM layers - input layer, Dropout layer, Maxpool Layer, Dense layer - 256 feature maps, Dense layer with 1 feature map.
* Fit the model

**Output**
**Accuracy**
