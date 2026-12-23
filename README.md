# MNIST Digit Classification using Neural Networks

## Overview

This project demonstrates how to build and train a basic Artificial Neural Network (ANN) using TensorFlow and Keras to recognize handwritten digits from the MNIST dataset.

The model takes handwritten digit images as input and predicts which digit they represent, from 0 to 9.

## Dataset

The project uses the **MNIST dataset**, which contains:

- 60,000 training images.
- 10,000 testing images.
- Each image is a grayscale image of size 28 × 28 pixels.
- 10 possible output classes (digits 0–9).

The dataset is loaded directly using `tensorflow.keras.datasets.mnist`.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy

## Project Workflow

1. Import the required TensorFlow and Keras libraries.
2. Load the MNIST dataset.
3. Normalize pixel values by dividing them by 255.
4. Convert target labels into categorical (one-hot encoded) format.
5. Build a Sequential Neural Network.
6. Compile the model using the Adam optimizer and categorical cross-entropy loss.
7. Train the model using the training dataset.

## Neural Network Architecture

The model consists of the following layers:

| Layer | Configuration | Purpose |
|---|---|---|
| Input | 28 × 28 | Accepts handwritten digit images |
| Flatten | 784 neurons | Converts the 2D image into a 1D vector |
| Dense | 128 neurons, ReLU | Learns patterns and features |
| Output Dense | 10 neurons, Softmax | Predicts probabilities for digits 0–9 |

### Model Configuration

- **Optimizer:** Adam
- **Loss Function:** Categorical Crossentropy
- **Evaluation Metric:** Accuracy
- **Epochs:** 5
- **Batch Size:** 32
- **Activation Functions:** ReLU and Softmax

## Installation

Install the required library:

```bash
pip install tensorflow
```

## Run the Project

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd YOUR_PROJECT_FOLDER
```

Run the Python script or execute the notebook cells.

## Learning Outcomes

Through this project, I explored:

- Loading datasets using TensorFlow/Keras.
- Data normalization and preprocessing.
- One-hot encoding of categorical labels.
- Understanding Flatten and Dense layers.
- Building a Sequential Neural Network.
- Understanding activation functions such as ReLU and Softmax.
- Compiling and training a neural network.
- Understanding optimizers, loss functions, epochs, and batch sizes.

## Future Improvements

- Evaluate the trained model on the test dataset.
- Experiment with different numbers of hidden layers and neurons.
- Improve classification accuracy.
- Visualize training and validation accuracy.
- Explore Convolutional Neural Networks (CNNs) for image classification.

---

**Project:** Handwritten Digit Recognition using Neural Networks  
**Dataset:** MNIST  
**Framework:** TensorFlow / Keras
