## Python and Deep Learning: Special Topics

Rajeshwari Sai Aishwarya Puppala

Student ID: 16298162

Class ID: 35

Deep Learning-In class programming:6

## Objectives

1. Add one more hidden layer to autoencoder

2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstructionusing Matplotlib

3. Repeat the question 2 on the denoisening autoencoder

4. Plot loss and accuracy using the history object

## Import Statements

Import all the packages required for this usecase

### Model1 with Hidden Layer
* Add one more hidden layer to autoencoder.
* From the above code one hidden layer is added to the side of encoder and one to the side of decoder. 

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/code1.PNG)


## Dataset Division & Fit Data

Divide the dataset into train and test data and fit the model.

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/code2.PNG)


![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/Output1.PNG)


## Visualize the Input and Reconstructed representation of Images

The input and reconstructed representation of the autoencoder. 

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/code3.PNG)

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/code4.PNG)


### Results

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/Output2.PNG)

## Loss and Accuracy Plot

### Accuracy

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/code5.PNG)


![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/output3.PNG)

## Loss

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/code6.PNG)

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/output4.PNG)



## Add Noisy Factor and fitting data

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/code7.PNG)


## Visualizing the Input and Reconstructed representation of Images

* The input and noisy images and noisy reconstructed representation of the autoencoder.

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/code8.PNG)

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/code9.PNG)


### Result

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/output5.PNG)


## Accuracy and Loss plot

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/code10.PNG)

### Accuracy plot

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/output6.PNG)

### Loss Plot

![](https://github.com/Saiaishwaryapuppala/CSEE5590_python_Icp/blob/master/DL_ICP6/Documentation/output7.PNG)



















