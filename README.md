# Fruit_Classification_CNN
Created Fruit Classification using CNN 
This project presents a deep learning-based approach for multi-class fruit image classification using Convolutional Neural Networks (CNNs).
The model is designed to accurately identify different types of fruits from images and also supports predictions on user-uploaded inputs.


Tech Stack
Programming Language: Python
Framework: TensorFlow / Keras
Libraries: NumPy, Matplotlib
Environment: Jupyter Notebook / Google Colab


Model Architecture

The CNN model consists of:

Convolutional layers for feature extraction
MaxPooling layers for dimensionality reduction
Flatten layer for vector conversion
Fully connected dense layers
Dropout layer to prevent overfitting
Softmax activation for multi-class classification

Results
Achieves strong performance on test data
Capable of generalizing to new input images
Provides prediction confidence scores

Custom Image Prediction

Users can upload their own fruit images and obtain predictions from the trained model.
The system processes the image, performs classification, and displays the predicted label along with confidence.

Project Structure
fruit-classification-cnn/
│── main.py / notebook.ipynb
│── model/
│── utils/
│── README.md
