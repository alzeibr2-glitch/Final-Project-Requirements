Final Project Requirements

Computer Vision Systems Development

Abdulrahman Mohammed Abdullah

1.  Project Overview

This project aims to develop a deep learning model capable of
automatically identifying and classifying Saudi date fruits into nine
different varieties based on images.

The project covers the complete Computer Vision workflow, including data
exploration, preprocessing, data augmentation, CNN development, transfer
learning, fine-tuning, model evaluation, performance comparison, and
model deployment using ONNX.

The main objective is to build an accurate, efficient, and lightweight
image classification model that can potentially be integrated into
mobile applications.

2.  Problem Description

Traditional date classification relies on manual inspection, which
requires experience, time, and effort. Some Saudi date varieties have
similar visual characteristics, particularly in terms of color, shape,
and size, making accurate classification challenging.

This project addresses this problem by developing an automated image
classification system using deep learning.

The proposed system analyzes an image of a date fruit and predicts its
variety, helping improve classification efficiency, consistency, and
speed.

3.  Dataset & Models Used

Dataset

The project uses the Date Fruit Image Dataset in Controlled Environment
from Kaggle.

Dataset size: Approximately 3.1 GB.

Number of classes: 9 Saudi date varieties.

Image type: Digital images of date fruits.

Dataset organization: Separate folders for each variety.

Dataset Source: Kaggle -- Date Fruit Image Dataset

Dataset Splitting

The dataset was divided into three subsets using stratified sampling to
maintain the same class distribution across all subsets.

| Dataset \| Percentage \| Purpose \|

| --- \| --- \| --- \|

| Training \| 70% \| Used to train the models. \|

| Validation \| 15% \| Used to monitor performance and select the best
  model. \|

| Testing \| 15% \| Used for final evaluation on unseen images. \|

Models Architecture

Four deep learning architectures were implemented and compared.

| Model \| Approach \| Description \|

| --- \| --- \| --- \|

| Custom CNN \| Training from scratch \| Three convolutional blocks
  using Conv2D, ReLU, and MaxPooling, followed by Adaptive Average
  Pooling, Dropout (0.3), and a Fully Connected layer. \|

| ResNet18 \| Transfer Learning + Fine-Tuning \| Pretrained ResNet18
  with frozen feature extraction, followed by fine-tuning of layer4. \|

| MobileNetV3-Small \| Transfer Learning \| Pretrained lightweight
  architecture with frozen feature extraction. \|

| EfficientNet-B0 \| Transfer Learning \| Pretrained EfficientNet
  architecture with frozen feature extraction. \|

4.  Workflow / Architecture

The project follows these main stages:

Kaggle Dataset

| 

v

Data Exploration (9 Classes)

| 

v

Dataset Splitting (70% / 15% / 15%)

| 

v

Image Preprocessing

(Resize 256 -\> Crop 224 -\> ToTensor -\> Normalize)

| 

v

Data Augmentation (Training Only)

(Random Crop, Horizontal Flip, Rotation, ColorJitter)

| 

v

DataLoaders (Batch Size = 32)

| 

v

Deep Learning Models

| 

+---- Custom CNN

| 

+---- ResNet18 (Frozen)

| 

+---- MobileNetV3-Small (Frozen)

| 

+---- EfficientNet-B0 (Frozen)

| 

v

Class Imbalance Handling

(Weighted CrossEntropyLoss)

| 

v

ResNet18 Fine-Tuning

(Unfreeze layer4, Learning Rate = 0.0001)

| 

v

Model Evaluation

(Accuracy, Precision, Recall, Macro-F1)

| 

v

Performance Comparison

(Inference Time and Model Size)

| 

v

Testing on New Images

| 

v

ONNX Model Export

| 

v

Deployment

Image Preprocessing

All images undergo the following preprocessing steps:

Resize images to 256 × 256 pixels.

Crop images to 224 × 224 pixels.

Convert images into PyTorch tensors.

Normalize images using ImageNet mean and standard deviation.

Data Augmentation

Data augmentation is applied only to the training dataset to improve
generalization and reduce overfitting.

The techniques include:

Random Crop.

Random Horizontal Flip.

Random Rotation (15 degrees).

Color Jitter.

Training Configuration

| Parameter \| Value \|

| --- \| --- \|

| Image Size \| 224 × 224 \|

| Batch Size \| 32 \|

| Number of Epochs \| 5 \|

| Loss Function \| CrossEntropyLoss \|

| Optimizer \| Adam \|

| Standard Learning Rate \| 0.001 \|

| Fine-Tuning Learning Rate \| 0.0001 \|

| Dropout \| 0.3 \|

| Best Model Selection \| Highest Validation Accuracy \|

The best-performing checkpoint is saved based on validation accuracy.

5.  Results & Evaluation

All models are evaluated using the independent test dataset to measure
their classification performance and computational efficiency.

Evaluation Metrics

The following evaluation metrics are used:

Accuracy: Measures the overall percentage of correctly classified
images.

Precision: Measures the proportion of correct positive predictions.

Recall: Measures the model's ability to identify actual instances of
each class.

Macro-F1 Score: Calculates the average F1 score across all nine classes,
giving equal importance to each variety.

Inference Time: Measures the average time required to classify one
image.

Model Size: Measures the storage space required by each trained model.

Model Comparison

The following table should be completed using the actual results
obtained from Steps 14 and 16 of the project notebook.

| Model \| Accuracy \| Precision \| Recall \| Macro-F1 \| ms/photo \|
  Size (MB) \|

| --- \| --- \| --- \| --- \| --- \| --- \| --- \|

| Custom CNN \| --- \| --- \| --- \| --- \| --- \| --- \|

| ResNet18 (Frozen) \| --- \| --- \| --- \| --- \| --- \| --- \|

| MobileNetV3-Small \| --- \| --- \| --- \| --- \| --- \| --- \|

| EfficientNet-B0 \| --- \| --- \| --- \| --- \| --- \| --- \|

| ResNet18 (Fine-Tuned) \| --- \| --- \| --- \| --- \| --- \| --- \|

Note: Actual evaluation results must be inserted from the notebook. No
performance values have been assumed.

Confusion Matrix

A Confusion Matrix is generated to visualize the classification
performance across the nine date varieties.

It helps identify:

Correctly classified images.

Misclassified images.

Date varieties with similar visual characteristics.

Classes that require additional training data or model improvements.

Model Selection

The best-performing model is selected based on its Macro-F1 score,
considering the balance between classification precision and recall
across all nine varieties.

Model Deployment

The selected model is saved in two formats:

best_model.pt: The trained PyTorch model.

date_classifier.onnx: The exported ONNX model.

An ONNX validation test is performed to verify that PyTorch and ONNX
Runtime produce consistent predictions for the same input image.

A live camera classification feature is also included as an additional
demonstration.

6.  Technologies Used

| Technology \| Purpose \|

| --- \| --- \|

| Python \| Main programming language \|

| PyTorch \| Deep learning model development and training \|

| Torchvision \| Image transformations and pretrained models \|

| Scikit-learn \| Evaluation metrics and dataset splitting \|

| NumPy & Pandas \| Data processing and analysis \|

| Matplotlib & Seaborn \| Data visualization and evaluation charts \|

| Pillow & OpenCV \| Image processing and camera integration \|

| KaggleHub \| Dataset downloading \|

| ONNX \| Model export and deployment \|

| ONNX Runtime \| Running and validating the exported model \|

| Google Colab \| Development and GPU-based training \|

Development Environment: Google Colab with NVIDIA T4 GPU.

7.  How to Run the Project

Google Colab

Open Date_Fruit_Final_Project.ipynb in Google Colab.

Select Runtime → Change runtime type.

Choose T4 GPU as the hardware accelerator.

Run the notebook cells sequentially from top to bottom.

If Kaggle authentication is required, execute kagglehub.login() and
download the dataset again.

After training, review the evaluation results and generated model files.

Local Environment

Install the required dependencies using:

pip install torch torchvision scikit-learn pandas numpy matplotlib
seaborn pillow tqdm kagglehub onnx onnxruntime opencv-python

Then:

Download the project notebook.

Configure the dataset path to ./data.

Run the notebook in a compatible Python environment.

Ensure that the required dependencies are installed.

Live Camera Demonstration

The live camera feature is an additional project demonstration.

Download the trained best_model.pt file.

Run Step 18 on a local computer.

Allow camera access.

Press Q to stop the camera demonstration.

Note: Direct camera access is not supported in the standard Google Colab
environment.

8.  Future Improvements

Several improvements can be implemented to enhance the model's accuracy,
efficiency, and practical usability:

Extended Training: Increase the number of training epochs and experiment
with different learning rates.

Advanced Fine-Tuning: Unfreeze additional layers, such as layer3 and
layer4, in ResNet18.

Model Optimization: Apply fine-tuning to MobileNetV3-Small and
EfficientNet-B0.

Dataset Expansion: Add more images and additional Saudi date varieties.

Real-World Images: Include images captured under different lighting
conditions and natural backgrounds.

Advanced Architectures: Explore Vision Transformers and other modern
deep learning architectures.

Model Compression: Apply quantization and pruning to reduce model size
and improve inference speed.

Application Development: Build a mobile or web application that uses the
exported ONNX model for real-time date classification.

9.  SDAIA Academy

This project was developed as part of the Computer Vision learning
journey at SDAIA Academy, demonstrating practical applications of deep
learning in image classification.

SDAIA Academy GitHub Repository: : https://github.com/SDAIAAcademy
