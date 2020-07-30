**CSEE-5590-CS490-Python-and-Deep-Learning_Project_Exam2**

**This project is about five different questions which we must solved using given methods and importing respective libraries and methods.**
**The objective of this project is it will cover all the concepts which we have learned in the class. To learn different algorithms, models and its advantages, disadvantages, and its accuracy. We can compare best model which suits to our dataset.**

***

**Q.1  Implement text classification on the review’s sentiment dataset using CNN model.**

**a. Include Embedding layer in the design of your models and report if that leads to a better performance**
**b. Plot loss of the model and report if you see any overfitting problem**
**c. What techniques you can apply to fix overfitting model**

**Answer:**

Approaches & Workflow:

1)Imported required libraries and loaded given test and train dataset.
2)	Calculating number of classes by passing target value to to_categorical() function.
3)	Drop target column from training data.
4)	Preprocessing and data cleaning.
5)	Splitting train data into train data and validation data.
6)	Padding data, so that CNN will get equal length of data.
7)	Creating a model and adding Embedding and convolution layers.
8)	Fitting the model and calculating validation accuracy.
9)	Plotting a loss
10)	Adding dropout layer and calling early stopping method for fixing overfitting.

***

**Q2. Implement text classification on the 20news_group dataset using LSTM model.**
**a. Include Embedding layer in the design of your models and report if that leads to a better performance**
**b. Plot loss of the model and report if you see any overfitting problem**

**Answer:**

In this task first read all required libraries and read our data set fetch_20newsgroup which contains 18000 news group posts on 20 topics taking subset as train and test. Tokenizing sentences into words  and Using pad_sequences making their length equal. Now creating our LSTM model with adding some hidden layers and an output layer. Fitting our train data to the created model and calculating accuracy scores before adding embedding layer.  

a)For this task added one embedded layer and some other layers and  built model and fitted train data on new model and calculated accuracy scores which increases score. 

![](https://github.com/sandeepsalkuti/CSEE-5590-CS490-Python-and-Deep-Learning_Project_Exam2/blob/master/Screenshots/task2res-1.JPG)

![](https://github.com/sandeepsalkuti/CSEE-5590-CS490-Python-and-Deep-Learning_Project_Exam2/blob/master/Screenshots/task2res-2.JPG)

b)For this task using history object loss and accuracy are plotted. For loss validation data fits more than train data. So there exists overfitting issue.
![](https://github.com/sandeepsalkuti/CSEE-5590-CS490-Python-and-Deep-Learning_Project_Exam2/blob/master/Screenshots/task2res-3.JPG)


***

**Q3.Implement image classification with CNN model, using one of the below datasets:**

https://www.kaggle.com/slothkong/10-monkey-species
     
https://www.kaggle.com/prasunroy/natural-images

**a.Report your classification result with and without doing scaling**
**b.Save the model and then predict on one of the test data. Report the prediction and check if it has been predicted correctly or not.**

**Answer:**

For this task we used natural-images dataset by downloading dataset locally and reading it the program. Initially imported all required libraries from Keras and TensorFlow. Loaded our data from local directory and checked count of number of images in each class and plotted a bar chart visually to get clear picture. Then installed opencv which is used to solve computer vision problems and read image and resized image into 32 * 32 now converting these into Numpy arrays.  Shuffling the Data as we have all the image labels as groups and by using to_categorical converting integer data into one hot vector from. Now splitting our data using train_test_split and building our CNN model with conventional layer, pooling layer and adding drop out and so on. At the end compiling the model and fitting data to model and calculating accuracy score. Saving our model using .h5 model and predicting test image from the saved model. 

a)Now scaling our data and fitting our model with scaled data. Saving this new model and predicting test images from the model along with calculating accuracy score.
Score before scaling is: The Accuracy is: 79.13043478260869
Score after scaling is: The Accuracy is: 90.20289855072464
By observing above scores scaling data gives better accuracy. Below is screenshot of results.

![](https://github.com/sandeepsalkuti/CSEE-5590-CS490-Python-and-Deep-Learning_Project_Exam2/blob/master/Screenshots/task3res-1.JPG)

![](https://github.com/sandeepsalkuti/CSEE-5590-CS490-Python-and-Deep-Learning_Project_Exam2/blob/master/Screenshots/task3res-2.JPG)

b)For this task we have saved our model previously in task a so now we are predicting one of the test data from saved model. By observing results it shows that they predicted correctly like class names match with predicted images. Below is screenshot of predicted images.

![](https://github.com/sandeepsalkuti/CSEE-5590-CS490-Python-and-Deep-Learning_Project_Exam2/blob/master/Screenshots/task3res-3.JPG)

***

**Q.4)The purpose of this question is to learn about text generation. Use New York Times Comments and Headlines to train a text generation language model which can be used to generate News Headlines**
**a.Pass a sample headline or word to the model and predict the generated headline.**

**Answer:**

a)Text generation is type of language modelling process. A trained process tries to learn occurrent of next based on before word in a text.  At starting importing all required libraries and loading the dataset of news headlines. Then cleaning our data like removing any punctuations and at end lowering all the words. As keras has in built library for tokenization which provides tokens and their index in corpus. So now text document is converted into sequence of tokens. As they have different lengths using pad_sequences making their length equal and creating predictors and labels. Now creating model with LSTM by adding embedding, hidden and output layers and compiling model along with fitting our data on the model. Now writing function for predicting next word based on input word given and we can see in screenshot below the result obtained.

![](https://github.com/sandeepsalkuti/CSEE-5590-CS490-Python-and-Deep-Learning_Project_Exam2/blob/master/Screenshots/task4res-1.JPG)

***

**5)Apply Autoencoder on the Cifar_10 dataset and then pass the result of Autoencoder to CNN or LSTM or three layers model to classify data**
**a.Repeat the same thing with PCA (apply PCA on the dataset and then pass the result to CNN or LSTM or three layers model)**
**b.Compare the result of both approach**

**Answer:**

Here we have used autoencoder, is used for encoding and decoding , and mainly used for dimensionality reduction.it is also used to eliminate the noise. here we are passing the input to CNN.
->we cant use fully connected networks because it requires more weights and leads to over fitting
->we are applying filter through out the image to classify the image
->after that, we pass it to relu layer inorder to remove all -ve values from filtered images and replaces with zero and remaining values as same.then we pass it to pooling layer inorder to reduce the size of image by keeping windows and taking max value from it 
->here we are stacking up all layers once again by applying conv,relu,pooling we got 4*4 to 2*2.next we are using fully connected layer to stack it into single vector







