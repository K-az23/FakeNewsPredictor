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

### Option 1: Pretrained Setup, Google Colab (Quickest and Recommended)

The notebook supports a standalone inference without rerunning the training pipeline or mounting the datasets into the Google Drive. 

1. Clone or download this repository, and make sure it is the .ipynb version.
2. Open/Upload the main '.ipynb' file in Google Colab.
3. Navigate towards the bottom of the notebook to cell **IV-A: Model Deployment & Unified Inference**.
4. Execute part IV-A to initiate the pretrained CLIP encoders, classifiers, and scalers, and wait for cell to be fully finished.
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
3. After getting to and running IV-B you will be prompted for a zip file that should be named 'personal_test.zip' and which follow the 'README_pset.txt' that will be provided in this repository. The zip will automatically be extracted and evaluated, outputting the results.
4. Continue to run Part IV-C for the benchmark comparison conducted in the earlier cells, and Part V to have a visualization of a few correct and incorrect predictions



## Upload/Run Harness

Part IV-B provides an interactive upload and evaluation
harness for running the trained multimodal classifier
on user-provided datasets.

The harness automatically:

- Accepts a ZIP archive through Google Colab.
- Extracts the uploaded dataset.
- Locates the metadata CSV and associated images.
- Executes predict_multimodal() for each post.
- Compares predictions against ground truth labels.
- Calculates accuracy, Macro-F1 and per-class metrics.
- Generates a confusion matrix and error analysis.
- Exports evaluation results as CSV files.

### Input Dataset Structure

The uploaded ZIP should follow this structure:

personal_test.zip
├── meta.csv
└── images/
    ├── example_01.jpg
    ├── example_02.jpg
    └── ...

Refer to README_pset.txt for the required metadata
columns, label conventions and dataset formatting.

### Evaluating a New Dataset

Enable FORCE_NEW_UPLOAD in Part IV-B and rerun the
cell to upload a different compatible dataset.

The pretrained classifier does not need to be retrained
when evaluating a new dataset.

### Prediction Entry Point

The primary prediction entry point is predict_multimodal(),
defined in Part IV-A.

The function accepts a headline, image and associated
metadata and returns a binary classification along
with estimated probabilities for both classes.

Classification labels:

- 0 = Real
- 1 = Fake



## Dependencies

This project was developed in Google Colab, using Python. 
Google Colab is the recommended environment because most required libraries are already installed. 

### Core Dependencies (Parts IV-A - V)

- PyTorch / Pretrained model execution and tensor processing.
- Transformers / Loading CLIP models and processors.
- Scikit-learn / Logistic Regression and evaluation metrics.
- Numpy / Numerical operations and feature concatenation.
- Pandas / Dataset processing and evaluation tables.
- Pillow / Image loading and preprocessing.
- Joblib / Loading the trained classifier and scalers.
- Requests / Retrieving model artifacts from GitHub.
- Matplotlib / Prediction visualizations.
- IPython / Notebook output formatting.


### Additional Training Dependencies (Parts I - III)

- Torchvision / Image transformations and CNN baseline
- Beautiful Soup 4 / Web scraping and article data extraction
- tqdm / Processing and downloading progress indicators



## End-to-End Verification

The standalone inference pipeline was successfully
tested by executing Parts IV-A through V without
rerunning the preceding training sections.

The following functionality was verified:

- Pretrained CLIP model initialization.
- Corrected classifier retrieval from GitHub.
- Metadata scaler initialization.
- Personal test dataset upload and extraction.
- Multimodal feature extraction and classification.
- Automated batch evaluation.
- Performance metrics and confusion matrix generation.
- Error and prediction confidence analysis.
- CSV result export.
- Benchmark comparison display.
- Individual prediction visualizations.

The standalone inference pipeline does not require
access to the original training datasets or Google Drive.

----------------------------------------------------------

The entire notebook has also been successfully ran from start to end using the original training datasets by the entire 5 person team. 

The following functionality was verified:

- Google Drive mounting and dataset retrieval.
- Fakeddit and FakeNewsNet data collection and preprocessing.
- Image retrieval, validation, and cleaning.
- Metadata processing and standardization.
- Text and image feature extraction.
- Baseline model training and evaluation.
- Metadata leakage investigation.
- Domain-grouped cross-validation.
- Modality ablation studies.
- Cross-dataset training and evaluation.
- Binary label harmonization across datasets.
- Combined multimodal classifier training.
- Trained classifier and scaler export.
- Personal test dataset upload and evaluation.
- Performance metrics and benchmark comparisons.
- Automated error and confidence analysis.
- CSV result exports.
- Individual prediction visualizations.


Both execution methods are functional. The standalone inference
pipeline is recommended for users who want to evaluate new
datasets without repeating the model training process.



## Known Issues and Limitations

### Execution Limitations

- An internet connection is required for downloading
  the pretrained CLIP model and classifier artifact.
- Initial model loading may take longer in a fresh runtime.
- CPU inference may be slower than GPU inference.
- Full training requires access to the original datasets
  and the expected Google Drive directory structure.
- Input datasets must follow the required ZIP and CSV format.
- Part V uses predefined example indices intended for
  the supplied personal test dataset.

### Model Limitations

- Classification performance varies across datasets
  due to distribution shift.
- The personal test dataset contains only 20 examples.
- The personal test was reused to evaluate the label
  harmonization correction.
- The classifier currently demonstrates lower recall
  for fake content than real content.
- High prediction confidence does not guarantee
  a correct classification.

The model is a proof of concept for multimodal fake
news classification. It identifies learned statistical
patterns and does not independently verify factual claims.