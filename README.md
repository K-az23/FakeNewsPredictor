# Multimodal Fake News Detection

This is a machine learning project that investigates fake news classification using textual, visual, and metadata features. Its current primary focus is based on (trained/tested) a Reddit and Twitter (now X) dataset.

Developed as part of CIS 4397 at the University of Houston

## Project Overview

This project looks into the effectiveness of multimodal ML for distinguishing (classifying) real and fake content.

The system uses pretrained CLIP encoders for text and image conversion, which is then combined with standardized metadata features to perform binary classification using a trained Logistic Regression classifier. 

What this project includes:

- Data collection and preprocessing
- Traditional and pretrained model benchmarks
- Metadata leakage investigation
- Domain-grouped cross-validation
- Modality ablation studies
- Cross-dataset evaluation
- Label harmonization
- Independent personal test evaluation
- Automated error analysis
- Standalone multimodal inference

## Model Architecture

The final classifier combines three input modalities:
CLIP (text) + CLIP (image) + Metadata -> Logistic Regression Classifier -> [0][1] Prediction

| Modality | Method | Features |
---------------------------------
| Text | CLIP Text Encoder | 512 |
| Image | CLIP Image Encoder | 512 |
| Metadata | Numerical preprocessing and standardization | 4 |
| **Total** | **Feature concatenation** | **1,028** |

'0' - Real
'1' - Fake

The combined feature vector is passed into a trained
Logistic Regression classifier.

## Datasets

Two datasets are utilized for training and testing of the classifier, and one input dataset is open for evaluation.

Dataset / Purpose
Fakeddit / A Reddit based multimodal used for training and evaluation
FakeNewsNet / News article training and cross-dataset evaluation
Input Dataset / Used for personal test sets, will be prompted for a zip and will be used as an external evaluation.

The two training datasets were normalized with each other before training the final combined classifier.



## Setup and Execution

### Option 1: Pre-rendered Setup, Google Colab (Quickest and Recommended)

The notebook supports a standalone inference without rerunning the training pipeline or mounting the datasets into the Google Drive. 

1. Clone or download this repository, and make sure it is the .ipynb version.
2. Open/Upload the main '.ipynb' file in Google Colab.
3. Navigate towards the bottom of the notebook to cell **IV-A: Model Deployment & Unified Inference**.
4. Execute part IV-A to initiate the pretrained CLIP encoders, classifiers, and scalars, and wait for cell to be fully finished.
5. Execute Part IV-B and upload the external dataset to be evaluated when prompted, must be named 'personal_test.zip' and follow the recommended zip file setup.
6. Execute Part IV-C to display the benchmark comparison.
7. Execute Part V to visualize individual predictions.
8. The earlier cells in the notebook (Parts I-III) are not required for the standalone inference.


### Option 2: Full Setup, Google Colab (Original Datasets required)

The two datasets used for training must be downloaded and kept onto Googles 'My Drive'.
They can be found with the following links - 
https://github.com/entitize/fakeddit
https://github.com/KaiDMML/FakeNewsNet

Once they are in a Google Drive the cells can be ran in order from top to bottom. 

1. The first cell will ask for permission to access your Google Drive, then automatically look for and pull the first dataset (Fakeddit).
2. Cells when running for the first time will take longer due to having to download images and do url checks.
3. No issues should occur- After running IV-B you will be prompted for a zip file that should be named 'personal_test.zip' and which follow the 'README_pset.txt' that will be provided in this repository. The zip will automatically be extracted and evaluated, outputting the results.
4. Continue to run Part IV-C for the benchmark comparison conducted in the earlier cells, and Part V to have a visualization of a few correct and incorrect predictions
