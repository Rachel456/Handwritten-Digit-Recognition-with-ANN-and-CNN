**Assignment 2**: Handwritten Digit Recognition with ANN and CNN (35 marks)

**Problem statement**. A postal service wants to read handwritten digits automatically. Build neural networks that classify a digit image as 0–9, and find out whether a CNN does better than a plain ANN.

**Dataset**. digits_8x8.csv, 1,797 images. Columns pixel_0 to pixel_63 form an 8 × 8 image (values 0–16), and label is the digit.

**Tasks**

1.Display 10 sample images, scale pixels to 0–1, and split into training, validation and test sets (70:15:15). (4 marks)

2.Using NumPy only, train a network with one hidden layer (sigmoid or ReLU) and a softmax output. Code the forward pass, cross-entropy loss, backward pass and gradient descent update yourself. (10 marks)

3.Build an ANN in TensorFlow or PyTorch with at least two hidden layers. Compare Sigmoid, Tanh and ReLU using the SGD optimiser. (7 marks)

4.Build a CNN with convolution, pooling and fully connected layers. Keep kernels and pooling small because the images are only 8 × 8. (9 marks)

5.Plot loss and accuracy curves, show the confusion matrix and five misclassified images, and compare all models. (5 marks)

**Target**: at least 95% test accuracy with the CNN.

**Written question**: Briefly state the key idea behind AlexNet, VGG and ResNet, and why they are unnecessary for this dataset
