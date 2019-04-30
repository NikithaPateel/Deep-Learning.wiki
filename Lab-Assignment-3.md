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

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/code_screenshots/load_data.JPG)

* Build the sequential model.
* Fit the model plot the graph.

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/code_screenshots/create_model.JPG)

* Change the hyperparameters like learning rate, activation function, optimizer, batch size

**Output**

**Accuracy**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_1_accuracy.JPG)

**Graph of Loss on TensorBoard**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_1_tensor_board.JPG)

**Learning Rate** - parameter to decide the weight of the network.
**Learning Rate = 0.01**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_1_lr_low.JPG)

**Learning Rate = 10**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_1_lr_high.JPG)

**Batch Size - Factor to decide the amount of training data to be used in an iteration.**

**Batchsize = 32**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_1_batch_size_32.JPG)

**Batchsize = 1024**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_1_batch_size_1024.JPG)

**Optimizers  - To update the model in response to the output of the loss function.**

**Adam**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_1_optimizer_adamax.JPG)

**SGD**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_1_SGD_optimizer.JPG)

**Activation Function  - defines whether neurons must be active or not.**

**sigmoid**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_1_activation_sigmoid.JPG)


**tanh**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_1_activation_tanh.JPG)


### **2 Logistic Regression**


**Approach:** 
* Used heart data set.
* Created a sequential model.
* Used 'sigmoid' activation function.
* Optimizers = Adademax , SGD
* Plot graph on Tensor Board

**Workflow** 

* Load the model.
* Split the train and test data.

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/code_screenshots/task_2_normalization.JPG)

* Build the sequential model.
* Fit the model and plot the graph.
* Change the hyperparameters like learning rate, activation function, optimizer, batch size to improve the accuracy

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/code_screenshots/task_2_hyperparms.JPG)

**Output**
**Loss on Tensor Board**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_2_tensorboard.JPG)

**Accuracy** 

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_2_accuracy.JPG)

**Change in Hyperparameters to improve accuracy.**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_2_hyperparams.JPG)

### **3.Image classification with CNN model on Monkey species**

**Approach:**

* used monkey species data set
* created a sequential model and added convolution layer.
* fit the model and plot the accuracy and loss.

**Workflow**
* load monkey species data set.

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/code_screenshots/task3_load_model.JPG)

* using imagedatagenerator create train and test generator.
* build the model and classify data using CNN Classification.
* plot accuracy and loss.

![]( https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/code_screenshots/task_3_cnn.JPG)

**Output**

**Accuracy and loss graph**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_3_loss.JPG)

### **4. Implementation of text classification with CNN model**

**Approach**
Used movies dataset.
created a sequential model and added convolution layer.


**Workflow**
* load moviereviews data set.

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/code_screenshots/task_4_preprocessing.JPG)

* Tokenize the dataset.

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/code_screenshots/task_4_tokenization.JPG)

* Add convolution layers - input layer, Dropout layer, Maxpool Layer, Dense layer - 256 feature maps, Dense layer with 1 feature map.
* Fit the model

![](https://github.com/NikithaPateel/Deep-Learning/tree/master/output_lab3/code_screenshots)

**Output**
**Accuracy**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_4_accuracy.JPG)

### **5. Implementation of text classification with LSTMmodel**

**Approach**

Used movies dataset.
created a sequential model and added LSTM layer.

**Workflow**
* load moviereviews data set.
* Tokenize the dataset.
* Add LSTM layers - input layer, Dropout layer, Maxpool Layer, Dense layer - 256 feature maps, Dense layer with 1 feature map.
* Fit the model

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_5_cnn.JPG)

**Output**
**Accuracy**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/output_lab3/task_5_lstm_1.JPG)

### **6.CNN and LSTM models for the text classification**

Results show that LSTM model is good for test classification. It gave better accuracy when compared to CNN.

