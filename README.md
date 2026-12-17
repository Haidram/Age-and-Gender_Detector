# Age and Gender Detector

**A Python desktop app that predicts a person's age and gender from a photo using a Keras model.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

## Overview

The model is trained in a Jupyter notebook on the [UTKFace dataset](https://www.kaggle.com/datasets/jangedoo/utkface-new) and saved as `Age_Sex_Detector.h5`. A Tkinter GUI loads the saved model, lets you upload an image and shows the predicted age and gender.

## Features

- Upload an image from your computer through a simple GUI
- Predict age and gender with a pre-trained Keras model
- Retrain the model yourself from the included notebook

## Technology stack

| Purpose | Technology |
| --- | --- |
| Model training | Keras, NumPy, Jupyter Notebook |
| GUI | Tkinter, Pillow |
| Dataset | UTKFace |

## Project structure

| File | Purpose |
| --- | --- |
| [`gui.py`](gui.py) | Tkinter app: upload an image, run detection, show results |
| [`Model.ipynb`](Model.ipynb) | Data preparation and model training |
| `Age_Sex_Detector.h5` | Saved, trained model used by the GUI |
| [`opencv_basics.ipynb`](opencv_basics.ipynb) | OpenCV practice notebook |

## Installation

```sh
git clone https://github.com/Haidram/Age-and-Gender_Detector.git
cd Age-and-Gender_Detector
pip install keras tensorflow numpy pillow
```

Tkinter ships with most Python installations.

## Usage

### Run the pre-trained model
1. Run [`gui.py`](gui.py): `python gui.py`
2. Click **Upload an Image** and choose a photo
3. Click **Detect Image**
4. View the results

### Train the model yourself
1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/jangedoo/utkface-new)
2. Extract it into the repository folder
3. Open and run the [Model notebook](Model.ipynb)
4. Run [`gui.py`](gui.py), upload an image, click **Detect Image** and view the results

## Sample outputs

| | |
| --- | --- |
| ![Sample output 1](Sample_Output1.PNG) | ![Sample output 2](Sample_Output2.PNG) |
| ![Sample output 3](Sample_Output3.PNG) | ![Sample output 4](Sample_Output4.PNG) |
| ![Sample output 5](Sample_Output5.PNG) | |
