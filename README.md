# -Text-to-Image Translation Using Conditional Variational Autoencoder (CVAE)

Objective: To implement a CVAE, train it on a dataset of your choice (e.g., MNIST, Fashion
MNIST, or a dataset of images with associated attributes), and generate new data points 
conditioned on specified labels/attributes. 
Dataset: Choose one of the following datasets: 
• MNIST: Handwritten digits (0-9). Use the digit label as the conditional information. 
• Fashion-MNIST: Images of clothing items. Use the clothing category label as the 
conditional information. 
• (Optional) Custom Dataset: A dataset of your choice where each data point has an 
associated label or attribute that can be used as conditional information (e.g., faces 
with attributes like hair color, gender, etc.). 
Tools: Use TensorFlow, PyTorch, or another deep learning framework you are familiar with. 

Part 1: Data Preparation and Exploration (10 points) 
1. Load and Preprocess the Data: Load the chosen dataset and preprocess it as 
necessary. This may involve: 
o Rescaling pixel values to the range [0, 1] 
o One-hot encoding the labels/attributes 
2. Data Visualization: Create a function to visualize samples from the dataset. Plot a 
few examples of each class to get a sense of the data. 
3. Data Splitting: Split the dataset into training, validation, and test sets. 

Part 2: CVAE Model Implementation (40 points) 
1. Encoder Implementation: Implement the CVAE encoder network. The encoder 
should take both the input data and the one-hot encoded conditional information as 
input. The output of the encoder should be the mean (z_mean) and log variance 
(z_log_var) of the latent distribution. Your encoder should be a class that inherits 
from the appropriate base class of your chosen framework (tf.keras.Model or 
torch.nn.Module, for example). 
2. Decoder Implementation: Implement the CVAE decoder network. The decoder 
should take a sample from the latent space and the one-hot encoded conditional 
information as input. The output of the decoder should be the reconstructed data 
point. Like the encoder, your decoder should be a class. 
3. Reparameterization Layer: Implement a custom layer (or function, depending on 
your framework) to perform the reparameterization trick. This layer should take 
z_mean and z_log_var as input and output a sample from the latent space. 
4. CVAE Model Class: Create a CVAE class that encapsulates the encoder, decoder, 
and reparameterization layer. The CVAE class should have a method to perform the 
encoding, sampling, and decoding steps. It also should inherit from the base model 
class of your chosen framework. 

Part 3: Loss Function and Training (30 points) 
1. Loss Function Implementation: Implement the CVAE loss function. The loss 
function should include: 
o Reconstruction Loss: Use binary cross-entropy if working with binary 
images (e.g., MNIST), or mean squared error if working with continuous 
images. 
o KL Divergence Loss: Calculate the KL divergence between the approximate 
posterior distribution (encoder output) and the prior distribution (standard 
normal distribution). 
2. Training Loop: Implement a training loop for the CVAE. This should include: 
o Iterating over the training data in batches. 
o Passing the input data and conditional information through the encoder, 
reparameterization layer, and decoder. 
o Calculating the loss function. 
o Calculating the gradients and updating the model parameters using an 
optimizer. 
o Tracking the loss on the training and validation sets. 

Part 4: Conditional Generation and Evaluation (20 points) 
1. Conditional Generation: Write a function that takes a trained CVAE model and a 
conditional label/attribute as input and generates new data points conditioned on 
that label/attribute. 
2. Visualization of Generated Samples: Use this function to generate samples for 
multiple different labels or attributes, and visualize the results. Discuss whether the 
generated samples seem realistic and consistent with the specified conditions. 
3. Qualitative Evaluation: Explain in the comments on the notebook the challenges 
and solutions found to train the CVAE. Explain if a regularization technique was 
needed to generate better results. 
Submission: 
• A single Jupyter Notebook (.ipynb) file containing all your code, explanations, and 
results. 
Programming Assignment: Variational Autoencoder (VAE) 
Objective: To implement a VAE, train it on a dataset of your choice (e.g., MNIST, Fashion
MNIST, or a dataset of images), and generate new samples from the learned latent space. 
Dataset: Choose one of the following datasets: 
• MNIST: Handwritten digits (0-9). 
• Fashion-MNIST: Images of clothing items. 
• (Optional) CIFAR-10: More complex color images of various objects. 
Tools: Use TensorFlow, PyTorch, or another deep learning framework you are familiar with. 

Part 1: Data Preparation and Exploration (10 points) 
1. Load and Preprocess the Data: Load the chosen dataset and preprocess it as 
necessary. This may involve: 
o Rescaling pixel values to the range [0, 1] 
o Flattening the images (if using fully connected layers) or reshaping them for 
convolutional layers. 
2. Data Visualization: Create a function to visualize samples from the dataset. Plot a 
few example images to get a sense of the data. 
3. Data Splitting: Split the dataset into training, validation, and test sets. 

Part 2: VAE Model Implementation (40 points) 
1. Encoder Implementation: Implement the encoder network. The encoder should 
take an image as input and output the mean (z_mean) and log variance (z_log_var) of 
the latent distribution. Your encoder should be a class that inherits from the 
appropriate base class of your chosen framework (tf.keras.Model or 
torch.nn.Module, for example). Consider the use of convolutional layers for image 
processing. 
2. Decoder Implementation: Implement the decoder network. The decoder should 
take a sample from the latent space as input and output the reconstructed image. 
Like the encoder, your decoder should be a class. The decoder should reverse the 
layers and operation performed at the encoder. If the encoder uses CNN, the 
decoder must use Conv2DTranspose to generate a full image again. 
3. Reparameterization Layer: Implement a custom layer (or function, depending on 
your framework) to perform the reparameterization trick. This layer should take 
z_mean and z_log_var as input and output a sample from the latent space. 
4. VAE Model Class: Create a VAE class that encapsulates the encoder, decoder, and 
reparameterization layer. The VAE class should have a method to perform the 
encoding, sampling, and decoding steps. It also should inherit from the base model 
class of your chosen framework. 

Part 3: Loss Function and Training (30 points) 
1. Loss Function Implementation: Implement the VAE loss function. The loss 
function should include: 
o Reconstruction Loss: Use binary cross-entropy if working with binary 
images (e.g., MNIST), or mean squared error if working with continuous 
images. 
o KL Divergence Loss: Calculate the KL divergence between the approximate 
posterior distribution (encoder output) and the prior distribution (standard 
normal distribution). 
2. Training Loop: Implement a training loop for the VAE. This should include: 
o Iterating over the training data in batches. 
o Passing the input data through the encoder, reparameterization layer, and 
decoder. 
o Calculating the loss function. 
o Calculating the gradients and updating the model parameters using an 
optimizer. 
o Tracking the loss on the training and validation sets.

Part 4: Generation and Latent Space Exploration (20 points) 
1. Sampling from Latent Space: Write a function that samples random vectors from 
the learned latent space (e.g., by sampling from a standard normal distribution). 
2. Image Generation: Use the decoder to generate images from the sampled latent 
vectors. Visualize the generated images. Do they look like realistic samples from the 
dataset? 
3. Latent Space Interpolation (Bonus): Choose two images from the test set, encode 
them into the latent space, and then generate images by interpolating between 
these two latent vectors. Visualize the interpolated images. Comment on how 
smoothly the images change as you move through the latent space. your approach, challenges faced, and results. 
