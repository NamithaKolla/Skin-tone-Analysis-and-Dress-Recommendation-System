# 👗 Skin Tone Analysis and Dress Recommendation System

## 📌 Project Overview

The **Skin Tone Analysis and Dress Recommendation System** is a Python-based AI and Deep Learning project that analyzes facial images to identify skin tone and undertone categories and provides personalized fashion recommendations.

The system uses Computer Vision techniques for face detection and Convolutional Neural Networks (CNN) for skin tone and undertone classification. Based on the classification results, it recommends suitable clothing colours and dress styles using predefined fashion recommendation rules.

The main objective is to combine Artificial Intelligence, Image Processing, and Fashion Recommendation techniques to make personalized clothing suggestions.

## 🎯 Key Features

- **Face Detection:** Detects and extracts facial regions from uploaded images using OpenCV.
- **Skin Tone Classification:** Classifies skin tones into Light, Medium, and Dark categories using CNN.
- **Undertone Classification:** Identifies Warm, Cool, and Neutral undertones.
- **Image Preprocessing:** Resizes, normalizes, and prepares images for deep learning models.
- **Personalized Colour Recommendations:** Suggests suitable clothing colours based on predicted skin tone and undertone.
- **Dress Style Recommendations:** Provides clothing style suggestions based on body type and gender.
- **Shopping Assistance:** Generates relevant clothing search links from online shopping platforms.

## ⚙️ Project Workflow

1. **Image Input:** The user provides a facial photograph.
2. **Face Detection:** OpenCV Haar Cascade identifies and extracts the face.
3. **Image Preprocessing:** The cropped image is resized to 128 × 128 pixels and normalized.
4. **Skin Tone Prediction:** A CNN model classifies the skin tone into Light, Medium, or Dark.
5. **Undertone Prediction:** A separate CNN model identifies Warm, Cool, or Neutral undertones.
6. **Fashion Recommendation:** The predicted categories are mapped to suitable clothing colours.
7. **Dress Suggestions:** Predefined recommendation rules generate dress styles based on body type and gender.
8. **Final Output:** Displays personalized fashion suggestions and relevant shopping search links.

## 🧠 Methodology

### 1. Dataset Collection and Preparation
- Created separate image categories for different skin tones and undertones.
- Used Python and PIL to generate synthetic skin tone and undertone images.
- Used icrawler with Bing Image Crawler for image collection.
- Organized images into category-based directories.

### 2. Image Preprocessing
- Face detection using Haar Cascade.
- Facial region extraction and cropping.
- Image resizing to 128 × 128 pixels.
- RGB image conversion into NumPy arrays.
- Pixel normalization between 0 and 1.
- One-hot encoding of classification labels.

### 3. CNN Model Development
Developed separate Convolutional Neural Network models for skin tone and undertone classification.

**CNN Architecture:**
- Convolutional Layer (32 filters)
- Max Pooling Layer
- Convolutional Layer (64 filters)
- Max Pooling Layer
- Convolutional Layer (128 filters)
- Max Pooling Layer
- Flatten Layer
- Fully Connected Dense Layer (128 neurons)
- Dropout Layer (0.5)
- Softmax Output Layer (3 classes)

**Training Configuration:**
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Activation Function: ReLU and Softmax
- Epochs: 10 initially, followed by additional undertone training with augmentation
- Train-Test Split: 80:20

### 4. Data Augmentation
Applied the following techniques to improve training data diversity:
- Rotation
- Width and Height Shifting
- Shearing
- Zooming
- Horizontal Flipping

### 5. Fashion Recommendation
- Maps predicted skin tone and undertone combinations to suitable clothing colours.
- Uses predefined fashion rules for dress recommendations.
- Considers body type and gender when generating clothing style suggestions.
- Generates shopping search URLs for recommended clothing.

## 🛠️ Technologies and Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| Computer Vision | OpenCV, Haar Cascade |
| Image Processing | PIL, NumPy |
| Machine Learning | CNN, Classification |
| Data Augmentation | Keras ImageDataGenerator |
| Data Collection | icrawler, Bing Image Crawler |
| Development Environment | Jupyter Notebook, Google Colab |
| Version Control | Git, GitHub |

## 📊 Model Evaluation

The following accuracy values are recorded in the model evaluation outputs:

| Classification Model | Accuracy |
|---|---:|
| Skin Tone Classification | 96.67% |
| Undertone Classification | 95.00% |

*Note: These are experimental notebook results. Performance may vary on real-world images and different lighting conditions.*

## 💡 Applications

- AI-powered fashion recommendation platforms.
- Personalized clothing and colour selection.
- Fashion e-commerce applications.
- Virtual styling assistants.
- Smart wardrobe recommendation systems.

## 🚀 Future Enhancements

- Develop a user-friendly web application.
- Improve model performance using diverse real-world datasets.
- Implement advanced CNN architectures and transfer learning.
- Introduce real-time camera-based skin tone detection.
- Integrate personalized recommendations based on occasion and user preferences.
- Develop an interactive fashion recommendation dashboard.

## 👩‍💻 Author

**Kolla Namitha**

GitHub: [NamithaKolla](https://github.com/NamithaKolla)

