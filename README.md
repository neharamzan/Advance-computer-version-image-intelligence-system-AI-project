# VisionAI – Advanced Computer Vision & Image Intelligence System

## 📌 Project Overview

VisionAI is an AI-powered Computer Vision and Image Intelligence System developed using Deep Learning and Machine Learning techniques.

The main purpose of this project is to analyze images and perform different computer vision tasks, including image classification, object detection, and image segmentation.

The system integrates multiple Deep Learning models into one interactive dashboard using Gradio.

## 🎯 Project Objectives

- Develop an advanced computer vision system.
- Perform image classification using CNN.
- Detect objects in images using object detection models.
- Perform image segmentation using U-Net and SegFormer.
- Compare different CNN architectures.
- Analyze model accuracy and processing time.
- Provide an interactive user-friendly interface.

## ✨ Main Features

### 1. CNN Image Classification
- Classifies handwritten digits from 0 to 9.
- Uses a Convolutional Neural Network (CNN).
- Trained and evaluated using the MNIST dataset.
- Displays prediction probabilities.

### 2. Object Detection
- Detects multiple objects in uploaded images.
- Uses Faster R-CNN with ResNet50 FPN.
- Displays detected objects with bounding boxes and confidence scores.

### 3. Image Segmentation
- Uses U-Net for semantic image segmentation.
- Trained using the Oxford-IIIT Pet dataset.
- Uses SegFormer for transformer-based image segmentation.
- Displays original images and segmentation results.

### 4. CNN Architecture Comparison
Compares three Deep Learning architectures:

- VGG11
- ResNet18
- DenseNet121

The system compares their accuracy and training time.

### 5. Interactive Dashboard

The Gradio dashboard provides different tabs:

- CNN Classification
- YOLO Detection
- U-Net Segmentation
- SegFormer Segmentation

Users can upload images and explore different computer vision tasks.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyTorch | Deep Learning framework |
| Torchvision | Image datasets and computer vision models |
| TensorFlow/Transformers ecosystem | Transformer model integration through Hugging Face |
| Gradio | Interactive web dashboard |
| OpenCV | Image processing |
| NumPy | Numerical operations |
| Pandas | Data handling |
| Matplotlib | Data visualization |
| Scikit-learn | Model evaluation |
| Pillow (PIL) | Image processing |
| Hugging Face Transformers | SegFormer model |

## 🧠 AI Models Used

- CNN – Image Classification
- Faster R-CNN – Object Detection
- VGG11 – CNN Architecture
- ResNet18 – CNN Architecture
- DenseNet121 – CNN Architecture
- U-Net – Image Segmentation
- SegFormer – Transformer-Based Segmentation
- YOLO – Object Detection interface component

## 📂 Datasets Used

1. **MNIST Dataset:** Handwritten digit recognition.
2. **CIFAR-10 Dataset:** Image classification.
3. **Oxford-IIIT Pet Dataset:** Image segmentation.

Datasets are downloaded through the relevant PyTorch/Torchvision dataset utilities.

## ⚙️ Installation

### Step 1: Clone Repository

```bash
git clone https://github.com/YOUR-USERNAME/VisionAI.git
```

### Step 2: Open Project Folder

```bash
cd VisionAI
```

### Step 3: Install Required Libraries

```bash
pip install torch torchvision
pip install ultralytics transformers
pip install gradio matplotlib pandas
pip install scikit-learn pillow opencv-python
```

### Step 4: Run the Project

Open the Jupyter Notebook in Google Colab or Jupyter Notebook.

Run the notebook cells in sequence.

The Gradio interface is launched using:

```python
demo.launch(share=True)
```

## 🔄 How the System Works

1. The user uploads an image.
2. The user selects a computer vision task.
3. The selected AI model processes the image.
4. The system generates predictions or segmentation results.
5. Results are displayed through the interactive dashboard.

## 📊 Model Evaluation

The project evaluates models using:

- Classification Accuracy
- Training Time
- Loss
- Pixel Accuracy
- Inference Time
- Estimated FPS

## 🚀 Future Improvements

- Add more advanced computer vision models.
- Improve model accuracy through further training.
- Add real-time camera-based object detection.
- Improve dashboard design and responsiveness.
- Add downloadable prediction reports.
- Optimize models for faster image processing.

## 🎓 Academic Information

**Project Title:** VisionAI – Advanced Computer Vision & Image Intelligence System

**Project Level:** BS Computer Science

**Project Type:** Artificial Intelligence / Deep Learning / Computer Vision

**Development Environment:** Google Colab / Python

## 👩‍💻 Developed By

BSCS Project Team

## 📜 Disclaimer

This project is developed for educational and academic purposes. Model predictions depend on the training datasets, model architecture, and input image quality.
