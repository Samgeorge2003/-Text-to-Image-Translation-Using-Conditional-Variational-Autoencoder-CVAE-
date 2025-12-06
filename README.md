# -Text-to-Image Translation Using Conditional Variational Autoencoder (CVAE)

Objective: 
The goal of this assignment is to implement a Conditional Variational Autoencoder (CVAE) that can 
generate images from textual descriptions. You will use a dataset of image-text pairs to train the model, 
where the text acts as a condition for generating the corresponding image. 
Assignment Details 
1. Dataset: 
You will use the   CUB-200-2011   dataset, which contains images of birds along with textual descriptions. 
Each image is associated with multiple text descriptions that describe the bird in the image. -   Dataset Link:   [CUB-200-2011 Dataset](http://www.vision.caltech.edu/visipedia/CUB-200-2011.html) -   Dataset Structure:   - Images: `images/` folder containing bird images. - Text Descriptions: `text/` folder containing text files with descriptions for each image. 
2. Task:   
Your task is to implement a   Conditional Variational Autoencoder (CVAE)   that takes a textual description 
as input and generates an image that matches the description. 
3. Model Architecture:   
You will implement the following components of the CVAE: 
1.   Encoder:   - The encoder will take both the image and the corresponding text description as input. - It will encode the image into a latent space representation, conditioned on the text. - Use a   CNN-based encoder   for the image and an   LSTM or Transformer   for the text embedding. 
2.   Latent Space:   - The encoder will output the mean (`μ`) and log variance (`log_var`) of the latent space distribution. - Use the reparameterization trick to sample from the latent space: `z = μ + σ   ε`, where `ε` is sampled 
from a standard normal distribution. 
3.   Decoder:   
- The decoder will take the sampled latent vector `z` and the text embedding as input. - It will generate an image that matches the text description. - Use a   CNN-based decoder   to generate the image. 
4.   Loss Function:   - The loss function will consist of two parts: -   Reconstruction Loss:   Measures how well the generated image matches the original image (e.g., L1 
or L2 loss). -   KL Divergence:   Measures how close the latent space distribution is to a standard normal 
distribution. 
4. Training:   - Train the model using the CUB-200-2011 dataset. - Use   Adam optimizer   with a learning rate of `0.001`. - Train for   50 epochs   and monitor the loss. 
5. Evaluation:   - After training, evaluate the model by generating images from unseen text descriptions. - Use   FID (Fréchet Inception Distance)   to measure the quality of the generated images. - Visualize the generated images alongside the original images for qualitative assessment. 
Deliverables:   
1.   Code:   - A well-documented Python script or Jupyter Notebook containing the implementation of the CVAE. - Include comments and explanations for each part of the code. 
2.   Report:   - A short report (2-3 pages) summarizing your approach, model architecture, training process, and 
results. - Include visualizations of generated images and a discussion of the FID score. 
3.   Presentation:   - A 5-minute presentation explaining your approach, challenges faced, and results. 
