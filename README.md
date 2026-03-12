# Automated Post-Mortem Weapon Identification Using EfficientNet-Based CNN

## Overview

This project presents an AI-driven forensic analysis system designed to identify the probable weapon used in violent incidents by analysing post-mortem wound images.
The proposed solution leverages a deep learning architecture based on EfficientNet to perform automated image classification, enabling faster and more objective forensic assessments.

The system aims to support law enforcement agencies, forensic experts, and medical investigators by reducing dependency on manual wound examination and improving analytical consistency.

## Key Objectives

* Develop an automated weapon identification framework using deep learning
* Enhance accuracy and reliability in forensic wound pattern analysis
* Reduce investigation time through real-time prediction capability
* Provide a scalable digital platform for forensic evidence pre-assessment

## System Architecture

The system follows a multi-layer architecture consisting of:

* **Client Layer:** Web or mobile interface for image upload and result visualization
* **Application Layer:** Backend server (Flask/Django) handling API requests and workflow management
* **Processing Layer:** Image preprocessing, feature extraction, and prediction services
* **AI Model Layer:** EfficientNet-based Convolutional Neural Network for classification
* **Data Storage Layer:** Database support for storing image metadata and prediction logs

## Methodology

The proposed workflow includes the following stages:

1. **Dataset Preparation:**
   Collection and annotation of wound image datasets categorized by weapon type.

2. **Preprocessing:**
   Image resizing, normalization, and noise reduction to improve model performance.

3. **Model Training:**
   Implementation of a CNN architecture with convolutional, pooling, flatten, and dense layers.
   The model is trained using optimized loss functions and validation strategies to minimize overfitting.

4. **Prediction & Deployment:**
   The trained model is integrated into a web-based application where users can upload images and receive real-time weapon classification results.

## Features

* Automated classification of weapon-induced wound patterns
* EfficientNet architecture ensuring high accuracy with optimized computation
* Real-time prediction through an intuitive user interface
* Standardized preliminary forensic evidence generation
* Scalable and adaptable deployment framework

## Applications

* Digital forensic investigation support
* Crime scene analysis assistance
* Medical and legal documentation enhancement
* Smart surveillance and security analytics
* Research in forensic intelligence systems

## Technology Stack

* Python
* TensorFlow / PyTorch
* OpenCV
* Flask / Django
* HTML, CSS, JavaScript
* Deep Learning & Computer Vision

## Future Enhancements

* Integration with larger and diverse forensic datasets
* Multi-modal analysis combining image and contextual data
* Cloud-based deployment for remote accessibility
* Automated alert and reporting mechanisms
* Mobile application integration for field investigators

## Conclusion

This project demonstrates the potential of artificial intelligence in modern forensic science by enabling automated, accurate, and scalable weapon identification from wound patterns.
The proposed EfficientNet-based system contributes toward faster investigative workflows and improved decision-making in criminal justice processes.


## Authors

Sarita D Naik

AMC Engineering College
Department of Information Science and Engineering
