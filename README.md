# MNIST GAN Image Generation

This project implements a **Generative Adversarial Network (GAN)** using TensorFlow and Keras to generate realistic handwritten digit images based on the MNIST dataset.

---

##  Project Objective

The objective of this project is to train a GAN model to learn the underlying distribution of handwritten digits and generate new, realistic digit images from random noise.

---

##  What is a GAN?

A Generative Adversarial Network (GAN) consists of two neural networks:

- **Generator** → Creates fake images from random noise  
- **Discriminator** → Classifies images as real or fake  

Both models are trained together in an adversarial manner:
- The generator tries to fool the discriminator  
- The discriminator tries to correctly classify images  

Over time, the generator improves and produces realistic outputs.

---

## Model Architecture

###  Generator
- Input: 128-dimensional noise vector  
- Dense layer → Reshape → Upsampling → Convolution layers  
- Activation: LeakyReLU  
- Output: 28×28 grayscale image  
- Final activation: `tanh`

---

###  Discriminator
- Input: 28×28 grayscale image  
- Convolutional layers with stride  
- Dropout for regularization  
- Activation: LeakyReLU  
- Output: Probability (real or fake) using `sigmoid`

---

##  Training Process

- Dataset: MNIST handwritten digits  
- Images normalized to [-1, 1]  
- Binary crossentropy loss used  
- Optimizer: Adam (learning rate = 0.0002, beta_1 = 0.5)

### Training Steps:
1. Train discriminator on real and fake images  
2. Train generator via GAN to fool discriminator  
3. Repeat for multiple epochs  

---

## Results

- Generator produces digit-like images after training  
- Images are slightly blurred but structurally correct  
- Discriminator predictions converge to ~0.5 (uncertainty)  
- Loss values stabilize:
  - Discriminator ≈ 0.69–0.71  
  - Generator ≈ 0.75–0.82  

---

##  Visualizations

The project includes:

- Generated images at different epochs  
- Loss graph (Generator vs Discriminator)  
- Discriminator prediction visualization  
- Real vs Fake comparison  
- MNIST vs Generated image comparison  

---

## Challenges

- Training instability  
- Balancing generator and discriminator  
- Risk of mode collapse  
- Sensitivity to hyperparameters  

---

##  Conclusion

The GAN successfully learned to generate handwritten digit images from random noise. The results demonstrate that GANs can effectively learn complex data distributions and generate realistic outputs.

---

##  Technologies Used

- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  

---

##  Author

Amal Thomas

##  How to Run

1. Clone the repository:
```bash
git clone https://github.com/your-username/MNIST-GAN-IMAGE-GENERATION.git
