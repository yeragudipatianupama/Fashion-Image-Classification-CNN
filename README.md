# Fashion-Image-Classification-CNN
Deep Learning Fashion Image Classification using CNN
Deep Learning – Fashion Image Classification Using Convolutional Neural Networks (CNN)
1. Project Overview
The objective of this project is to develop a Convolutional Neural Network (CNN) model to classify fashion images into ten different clothing categories using the Fashion-MNIST dataset.

The model learns visual patterns, edges, textures and shapes from grayscale images and uses these features to identify the corresponding clothing category.

The project uses supervised deep learning to train the model on labelled fashion images and evaluate its classification performance on unseen test data.
2. Dataset Description
The project uses the Fashion-MNIST dataset, which contains:
Dataset	Records	Features
Training	60,000	785
Testing	10,000	785
Each image is represented by:
- 28 × 28 pixels.
- One grayscale channel.
- 784 pixel intensity values.
- One target label representing the clothing category.
The ten classification categories are:
Label	Fashion category
0	T-shirt/top
1	Trouser
2	Pullover
3	Dress
4	Coat
5	Sandal
6	Shirt
7	Sneaker
8	Bag
9	Ankle boot
3. CNN Architecture
A Convolutional Neural Network is a deep learning architecture particularly suited for image recognition and classification.

The architecture uses multiple layers to extract increasingly complex image features.
dev.to


Layer-wise explanation
1. Input Layer
- Accepts grayscale images of dimensions 28 × 28 × 1.
- Each image contains 784 pixel values.
- Pixel values are normalized to a range of 0 to 1.
2. Convolutional Layer (Conv2D)
- Applies learnable filters (kernels) to the input images.
- Extracts low-level features such as edges, curves, textures and patterns.
- Deeper convolutional layers can learn more complex clothing characteristics.
3. ReLU Activation Function

The Rectified Linear Unit introduces non-linearity.
\[
f(x)=\max(0,x)
\]

It replaces negative activation values with zero while retaining positive values.

4. MaxPooling2D Layer
- Reduces the spatial dimensions of feature maps.
- Retains the most prominent features.
- Reduces computational requirements and helps limit overfitting.
5. Flatten Layer

Converts multidimensional feature maps into a one-dimensional vector for classification.

6. Dense Layer
- Fully connected neural network layer.
- Combines extracted features.
- Learns relationships between image characteristics and fashion categories.
7. Dropout Layer

Randomly deactivates a proportion of neurons during training to reduce overfitting and improve generalization.

8. Output Layer

Uses 10 output neurons, corresponding to the ten fashion categories.

A Softmax activation function converts the output scores into class probabilities.
\[
P(y=i)=\frac{e^{z_i}}{\sum_{j=1}^{10}e^{z_j}}
\]

The category with the highest probability is selected as the predicted class.
4. Model Performance
92.70%
Observed test accuracy
The executed notebook displays approximately 92.7% classification accuracy.

The model successfully identifies several fashion categories, including trousers, dresses and T-shirts. Some misclassifications occur between visually similar categories, particularly shirts and pullovers.
5. Technical Stack
- Python
- NumPy
- Pandas
- Matplotlib
- TensorFlow
- Keras
- Convolutional Neural Networks
- KaggleHub
- Google Colab
6. Business and Practical Applications
The techniques demonstrated in this project can be applied to:
- Automated fashion product categorization in e-commerce.
- Image-based product search.
- Inventory classification.
- Fashion recommendation systems.
- Visual product recognition.
7. Conclusion
The project demonstrates the effectiveness of Convolutional Neural Networks in automated image classification. By learning hierarchical visual features through convolutional and pooling operations, the model achieves approximately 92.7% accuracy on the Fashion-MNIST test dataset.

The project provides practical experience in image preprocessing, feature extraction, deep learning model development, multiclass classification and model evaluation.
