# Chest_x_ray_Detection

🫁 Chest X-Ray Pneumonia Detection using Deep Learning

A deep learning-based medical image classification system that detects Pneumonia from chest X-ray images using Transfer Learning with VGG16. The model is trained on chest X-ray datasets and can classify images into Normal or Pneumonia categories.

📌 Project Overview

Pneumonia is a serious lung infection that can be diagnosed through chest X-ray images. This project leverages a pre-trained VGG16 Convolutional Neural Network to classify chest X-ray images accurately.

Instead of training a CNN from scratch, the project uses Transfer Learning, significantly reducing training time while achieving high classification performance.

🚀 Features
Detects Pneumonia from Chest X-Ray images
Transfer Learning using VGG16
Image preprocessing and augmentation
Binary image classification
TensorFlow / Keras implementation
Predicts Normal vs Pneumonia
Model saved for future inference
Easy to extend with a Streamlit web interface

🛠️ Technologies Used
Python
TensorFlow
Keras
VGG16 (ImageNet)
NumPy
Matplotlib
OpenCV (optional)
Streamlit (for deployment)
Jupyter Notebook

🧠 Model Architecture

The project uses VGG16 pretrained on ImageNet.

Input Image (224x224x3)
        │
        ▼
Pretrained VGG16
(Frozen Convolution Layers)
        │
        ▼
Flatten Layer
        │
        ▼
Dense Softmax Layer
        │
        ▼
Prediction
(Normal / Pneumonia)

⚙️ Training Configuration
Parameter	Value
Model	VGG16
Input Size	224 × 224
Optimizer	Adam
Loss Function	Categorical Crossentropy
Batch Size	10
Epochs	1 (can be increased for better performance)
Data Augmentation	Yes


📈 Data Augmentation

Training images are augmented using:

Rescaling
Horizontal Flip
Zoom
Shear Transformation

This improves the model's ability to generalize to unseen images.

🔍 Prediction Pipeline
Load trained model
Read Chest X-ray image
Resize to 224 × 224
Convert image to NumPy array
Apply VGG16 preprocessing
Predict class
Display result

Example Output:

Prediction:
Person is Affected By PNEUMONIA

or

Prediction:
Result is Normal
💻 Installation

Clone the repository

git clone https://github.com/it21302862/PNEUMONIA_Detection.git

cd chest-xray-pneumonia-detection

Install dependencies

pip install tensorflow keras numpy matplotlib streamlit
▶️ Run Training
python train.py
▶️ Run Prediction
python predict.py
▶️ Run Streamlit App
streamlit run app.py
📊 Model Output

The model predicts one of two classes:

Class	Description
NORMAL	Healthy Chest X-Ray
PNEUMONIA	Chest X-Ray indicates Pneumonia

Sanaya Samadhi

Software Engineer
AI & Machine Learning Enthusiast
Java | Spring Boot | Python | TensorFlow | Deep Learning | React
⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub!