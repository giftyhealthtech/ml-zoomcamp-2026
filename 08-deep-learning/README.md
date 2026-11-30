# Week 8: Neural Networks and Deep Learning

This week focused on **neural networks and deep learning using PyTorch**.

I explored how neural networks can be used for image classification by building a binary classification model to distinguish between images of curly and straight hair.

Using Python, PyTorch, NumPy, and Torchvision, I implemented a convolutional neural network (CNN), trained and evaluated the model, and explored how data augmentation affects model performance.

All practical work and experiments were implemented and executed in **Google Colab** using a Jupyter Notebook.

## Topics Covered

- Neural Networks
- Deep Learning fundamentals
- PyTorch tensors and operations
- Building neural network models with `torch.nn`
- Convolutional Neural Networks (CNNs)
- Convolutional layers (`Conv2d`)
- Max Pooling (`MaxPool2d`)
- Fully Connected Layers (`Linear`)
- Activation functions (ReLU and Sigmoid)
- Binary Classification
- Binary Cross-Entropy with Logits Loss
- Stochastic Gradient Descent (SGD)
- Backpropagation and optimization
- Training and evaluation loops
- Data preprocessing and normalization
- Image classification using Torchvision
- Data augmentation
- Model evaluation using loss and accuracy
- Reproducibility using random seeds

## Practical Work

The goal of this project was to build an image classification model that predicts whether a person's hair is curly or straight.

I used the fixed curly and straight hair dataset provided for the 2026 Machine Learning Zoomcamp homework.

The dataset contained:

- Training images: 800
- Held-out evaluation images: 201

The target classes were:

- `curly` — encoded as `0`
- `straight` — encoded as `1`

### Environment and Implementation

I implemented the homework in Google Colab using a Jupyter Notebook.

I downloaded the dataset directly from the provided GitHub release, verified its SHA-256 checksum, and extracted the archive in the Colab environment.

I used the available PyTorch and Torchvision libraries to build and train the model.

Rather than executing the provided `reference_train.py` script, I independently implemented the training pipeline in notebook cells, following the reference architecture, preprocessing, training, and evaluation procedures.

### Data Preparation and Preprocessing

I loaded the images using `torchvision.datasets.ImageFolder`.

I created separate datasets for baseline training, augmented training, and held-out evaluation.

For the baseline and evaluation datasets, I applied the following transformations:

- Resize images to `200 × 200`.
- Convert images to PyTorch tensors.
- Normalize images using ImageNet mean and standard deviation.

I also verified the class mapping to ensure that `curly=0` and `straight=1`.

### Building the Neural Network

I implemented a convolutional neural network using PyTorch's `nn.Module`.

The architecture consisted of:

- Convolutional layer: `Conv2d(3, 32, kernel_size=3)`.
- ReLU activation.
- Max pooling layer: `MaxPool2d(kernel_size=2)`.
- Flattening layer.
- Fully connected hidden layer with 64 neurons.
- ReLU activation.
- Output layer with one neuron.

The model produced a single logit for binary classification.

The total number of trainable parameters was:

`20,073,473`

### Loss Function and Optimization

I used `nn.BCEWithLogitsLoss()` as the loss function because the model performs binary classification and produces a single logit.

For optimization, I used Stochastic Gradient Descent (SGD) with:

- Learning rate: `0.002`
- Momentum: `0.8`

I used a batch size of `20` and trained the model for 10 epochs in each training phase.

### Baseline Training

I first trained the model using the original training images without data augmentation.

I implemented the training loop to:

- Set the model to training mode.
- Perform forward propagation.
- Calculate the binary cross-entropy loss.
- Perform backpropagation.
- Update model parameters using the optimizer.
- Calculate training loss and accuracy after each epoch.

After every epoch, I evaluated the model on the unchanged held-out evaluation dataset.

I recorded the following metrics:

- Training loss
- Training accuracy
- Evaluation loss
- Evaluation accuracy

### Data Augmentation

After completing baseline training, I continued training the same model and optimizer for another 10 epochs.

I replaced only the training transformation pipeline with data augmentation.

The augmentation techniques included:

- Random rotation up to 50 degrees.
- Random resized cropping.
- Random horizontal flipping.
- Image resizing and normalization.

The held-out evaluation dataset retained its original deterministic transformations.

This allowed me to investigate how introducing variations into training images affects the model's ability to generalize to unseen images.

### Model Evaluation

I evaluated the model using:

- Binary cross-entropy loss.
- Classification accuracy.
- Median training accuracy.
- Population standard deviation of training loss.
- Mean evaluation loss.
- Mean evaluation accuracy over the final five augmented training epochs.

I used `torch.sigmoid()` to convert model logits into probabilities and a threshold of `0.5` to determine the predicted class.

## Homework

This folder contains my Week 8 homework from DataTalksClub.

- Questions: [`homework.md`](homework.md)
- Solutions: [`homework.ipynb`](homework.ipynb)

The homework covered binary image classification, neural network architecture, parameter counting, baseline training, data augmentation, and model evaluation.

### Homework Results

| Question | Description | My Answer |
|---|---|---:|
| Q1 | Appropriate loss function | `BCEWithLogitsLoss()` |
| Q2 | Total trainable parameters | 20,073,473 |
| Q3 | Median baseline training accuracy | 0.81 |
| Q4 | Population standard deviation of baseline training loss | 0.139 |
| Q5 | Mean augmented evaluation loss | 0.587 |
| Q6 | Mean accuracy over the last five augmented epochs | 0.75 |

The numerical answers were obtained from my independent Google Colab implementation.

I also executed the provided reference implementation separately and compared its results with mine. All four numerical answers were within the homework's accepted tolerances.

## What I Learned

This week was my first hands-on experience working with neural networks and deep learning. Coming from traditional machine learning, I was introduced to a different approach to building and training predictive models using PyTorch.

Some of the key things I learned include:

- I had my first practical experience building a neural network from scratch using PyTorch's `nn.Module`.
- I learned how convolutional layers and max pooling work together to extract useful features from images.
- I gained an introduction to forward propagation, backpropagation, and how optimizers update model parameters during training.
- I learned the difference between logits and probabilities and why `BCEWithLogitsLoss()` is suitable for binary classification.
- I practised writing training and evaluation loops instead of relying entirely on high-level machine learning APIs.
- I learned how to load, resize, normalize, and transform images using Torchvision.
- I explored data augmentation and observed how introducing random variations into training images can affect model performance.
- I understood the importance of evaluating a model on a separate dataset that has not been augmented.
- I gained practical experience tracking training loss, evaluation loss, and classification accuracy across multiple epochs.
- I learned the importance of reproducibility when conducting machine learning experiments.

Working through this homework helped me connect the theoretical concepts of neural networks with their practical implementation.

## Conclusion

Week 8 marked my first practical step into deep learning.

Building a convolutional neural network for curly and straight hair classification introduced me to PyTorch and helped me understand the fundamental workflow of training neural networks.

Although this was my first hands-on experience with neural networks, implementing the training pipeline independently and comparing my results with the provided reference implementation made the learning experience particularly valuable.

I now have a foundation to build on as I continue exploring deep learning, computer vision, and more advanced neural network architectures.

## Acknowledgements

Thanks to [DataTalksClub](https://github.com/DataTalksClub) for the Machine Learning Zoomcamp curriculum and practical exercises.

Course repository: https://github.com/DataTalksClub/machine-learning-zoomcamp