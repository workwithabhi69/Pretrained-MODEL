# Pre-trained VGG-19 for Brain MRI Image Classification

## Research Paper

Krishnapriya, S. and Karuna, Y. (2023), **Pre-trained deep learning models for brain MRI image classification**, Frontiers in Human Neuroscience, 17:1150120.

DOI: 10.3389/fnhum.2023.1150120

## Project Description

This project implements the VGG-19 transfer-learning approach described in the selected research paper for binary brain MRI classification.

The paper compares four pre-trained CNN architectures:

- VGG-19
- VGG-16
- ResNet50
- Inception V3

VGG-19 produced the best reported result.

## Dataset

The paper uses the public Brain MRI Images for Brain Tumor Detection dataset.

Original dataset:
- 253 MRI images
- 155 tumor
- 98 non-tumor

After augmentation reported in the paper:
- 305 images
- 155 tumor
- 150 non-tumor

Dataset:
https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection

## Preprocessing

- OpenCV-based brain-region cropping
- Resize to 224 × 224
- Data augmentation
- Rotation up to 15
- Horizontal and vertical shift of 5%
- Horizontal and vertical mirroring
- Pixel rescaling

## Model

Pre-trained VGG-19 with ImageNet weights.

The convolutional base is frozen and a new binary classification head is trained.

## Training

- Optimizer: Adam
- Loss: Binary Cross-Entropy
- Epochs: 25
- Batch size: 16 in this implementation
- Input size: 224 × 224 × 3

## Evaluation

The notebook calculates:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Training/validation accuracy
- Training/validation loss
- VGG-19 feature maps

## Published VGG-19 Results

| Metric | Paper |
|---|---:|
| Accuracy | 99.48% |
| Precision | ~100% |
| Recall | 98.76% |
| F1-score | 99.17% |

The notebook calculates the implementation results automatically and compares them with these published values.

## Files

- `Abhishek_Gaikwad_Pretrained_Model_Lab_Assignment.ipynb`
- `README.md`

## Author

**Abhishek Gaikwad**  
MIT Academy of Engineering, Alandi, Pune
