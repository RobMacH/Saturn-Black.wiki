# Overview
The ABS Mind is our Machine Learning model that accepts .wav files for input and outputs a predicted class based on it's training dataset. It is a [k-Nearest Neighbours (k-NN)](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm#) model. This means it predicts, based on the metric (usually euclidean distance), the class of a datapoint based on it's training dataset. 

# Technical details
## Pickles
In order to not have to retrain the model every time an ABS Mind is created, the system is able to load a binary file containing object data from a previously trained ABS Mind. This uses the python [Pickle Serialisation Library](https://docs.python.org/3/library/pickle.html).

## AI Workflow
As k-NN is a [supervised learning](https://en.wikipedia.org/wiki/Supervised_learning) model, it requires input data and a desired output. Tn our case that would be audio data in the form of short .wav files containing audio from [specific locations](https://github.com/RobMacH/Saturn-Black/wiki/GP-South-Localisation) in GP South (input) and the specific location that audio data is from (output). There are four main steps to supervised learning:

1. Data collection
2. Data Preprocessing
3. Training
4. Prediction

### Data Collection  
Data collection is preformed by recording short audio segments from each location and tagging that data with the location identifier (6 - L2 Entry West, etc.) For the purpose of development, the ABS mind was built to classify audio clips from the [AudioMNIST](https://github.com/soerenab/AudioMNIST) dataset, a dataset of audio clips of various participants saying the numbers 0 through 9; an audio version of the image [MNIST](https://en.wikipedia.org/wiki/MNIST_database) dataset.

### Data Preprocessing
The data is processed and sanitised for training. As we use [dataframes](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html) we must first ensure each file is the same length, so we pad with zeros on the front and back of each binary buffer to the length of the longest file. We then perform Fourier Analysis on each frame, this outputs the power of specific component frequencies of each audio file, and add that to an array. We then add the array of frames to one dataframe, we make the array and attach that as it is more efficient than adding the frames one at a time. We cut off any frequencies higher than 7kHz and take the logarithm of each power. We then attach a 'class' column to the dataframe to tell the AI where each Fourier power spectrum *should* be classified as.

### Training
Once the data has been sanitised, we split it into training and testing data. The training data goes to train the model with the [Scikit-Learn K Neighbours](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html) library. This outputs a k-NN model that can be used to make further predictions. We then test the model to generate an accuracy score. Several values of k are tested from 1 to 100, and the model with the best accuracy is assigned to the ABS Mind self.knn_model variable for future predictions.

### Prediction
The best k-NN model is used to predict the class of new audio samples. The input is run through the same preprocessing steps as the training and test data, then fed to the model to predict the class. This can be done in real-time as new audio data comes in.

# Progress
15/5/24 - Laid groundwork for ABS, changed from K-RR to K-NN\
16/5/24 - Started data processing ABS_mind accuracy = 12%\
17/5/24 - Changed how the data is constructed, improved sampling, removed frequencies above 7kHz, accuracy = 24%\
18/5/24 - Finished data preprocessing\
19/5/24 - Reduced dimensionality in dataset, accuracy = 32%\
20/5/24 - Changed training dataset, accuracy = 42%\

The ABS mind is currently able to classify AudioMNIST audio samples with an accuracy of 42%

<img src="https://github.com/RobMacH/Saturn-Black/blob/main/wiki_images/cm_15_(k%3D49).png" alt="CM" width="400"/> <img src="https://github.com/RobMacH/Saturn-Black/blob/main/wiki_images/k_acc_15.png" alt="k accuracy" width="400"/>