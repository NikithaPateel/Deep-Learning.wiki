### **Project Name - Diabetic Retinopathy Detection**

**Team Members- Team ID**

Sai Sree Nikitha Pateel - 26
Mutha,Naga Venkata Satya Pranoop - 23

## **Introduction**

### **Objective**

* The objective of this project is to build a a classification model to identify the diabetic stage based on the retinal images.
* Training the model using CNN classification.
* Building a single page web application and integrating using Flask.

### **Motivation**

Diabetic Retinopathy (DR) is a constantly deteriorating disease, being one of the leading causes of vision impairment and blindness.Present approach of Diabetic retinopathy detection is a very laborious and time-intensive task, which heavily relies on the skill of a physician. Automated detection of diabetic retinopathy is essential to tackle these problems. Early-stage detection of diabetic retinopathy is also very important for diagnosis, which can prevent blindness with proper treatment.

### **Significance**

We are intending to do build a deep learning algorithm that reads the training data to understand the different stages of Diabetic Retinopathy. The trained data is cross-validated to obtain the accuracy of the built model.New data is given as input to the model. The model classifies the result  into any of the 5 different classes(NO DR, Mild DR, Moderate DR, Severe DR, Proliferate DR). This could be help doctor make a decision by taking his evaluation into consideration. This improves the chance of detection in early stage and reduces the manual efforts.

### **System Architecture**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/output/system_architecture.JPG)

### **Approach:**

* Used Kaggle dataset
* Performed data augmentation
* Built a sequential layer.
* Added Convolution Layers- input layer, Dropout layer, Maxpool Layer, Dense layer - 256 feature maps, Dense layer with 5 feature map.
* Compiled the model using Adam Optimizer with learning rate 0.0001.
* Trained the model with batch size 128,epochs 20.
* Build a single page web application to pass retina image as input and get the classification based on the predictions.

### **Workflow:**

Load the images from the respective directories.

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/code/load_model.JPG)

Pre process the images.
Build the sequential model usind CNN classification.

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/code/cnn_layer.JPG)

Plot the accuracy and loss

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/code/accuracy_plot.JPG)

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/output/accuracy.JPG)

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/output/Figure_1.png)

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/output/Figure_2.png)

save the model.

Load the trained model.

**Upload.html**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/code/upload_html.JPG)

app.py(to upload and predict)

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/code/app.JPG)

**Predict.html**

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/code/predict_html.JPG)

Upload the image that needs to be predicted.

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/output/upload_file.JPG)

Find the predicted values in the histogram plot.

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/output/predictions.JPG)

![](https://github.com/NikithaPateel/Deep-Learning/blob/master/project/output/probabilities.JPG)

### **Conclusion**

We hereby came with a general and productive conclusion by implementing Convolution neural networks classification model and implementing it on the data set, thereby training and testing our model to find out the stage of DR.
This structure is easy to deploy in doctor's office and would save additional cost and time required to put in for testing purposes in order to identify the stage of DR.

References:

https://datascience.stackexchange.com/questions/31167/how-to-predict-an-image-using-saved-model
https://www.kaggle.com/meenavyas/diabetic-retinopathy-detection
https://towardsdatascience.com/deploying-keras-deep-learning-models-with-flask-5da4181436a2










