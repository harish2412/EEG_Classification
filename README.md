# EEG Epilepsy Detection

A notebook that trains a CNN and an LSTM to classify EEG recordings from the Bonn EEG dataset into two groups.

## Background

This was a group project for IE 6400 Foundations of Data Analytics Engineering at Northeastern University. The notebook lists it as Project 3 by Group 17.

## How it works

**Data.** The Bonn dataset has five sets of recordings named F, N, O, S, and Z. The notebook loads 100 recordings from each set. Every recording has 4,097 samples, so the full array is 500 by 4,097. No values are missing.

**Labels.** The notebook treats sets Z and O as healthy and sets N, F, and S as seizure. That makes 200 recordings in one class and 300 in the other.

**Split.** The recordings are split 60/20/20 with stratification. That gives 300 for training, 100 for validation, and 100 for testing.

**Filtering and features.** The notebook applies a low-pass Butterworth filter at 50 Hz and plots raw and filtered signals side by side. It also computes features for each recording and prints them. The time features are mean, standard deviation, skewness, kurtosis, and RMS. The frequency features are the peak frequency and spectral entropy from Welch's method. The filtering and features are used for analysis, and the models train on the raw recordings.

**Models.** Both models are small Keras networks with a sigmoid output.

- The CNN has one 1D convolution layer with 64 filters, max pooling, and a 64 unit dense layer.
- The LSTM has one LSTM layer with 64 units.

Each is trained for 10 epochs with Adam and binary cross entropy. The LSTM is then trained for 10 more epochs with early stopping on validation loss.

## Results

| Model | Test accuracy | F1 |
|---|---|---|
| CNN | 77% | 0.68 |
| LSTM | 81% | 0.74 |

The accuracies come from the notebook output on the 100 recording test set. The F1 scores come from the Quantitative Analysis part of the Results and Evaluation section in `Project_Report.pdf`. The report notes that the LSTM made fewer false negatives than the CNN.

## Tech

- Python, NumPy, pandas, and SciPy
- TensorFlow and Keras for the models
- scikit-learn for the split and the metrics
- matplotlib and seaborn for the plots

## Data

The Bonn recordings are not in this repo. The notebook expects one folder per set (F, N, O, S, Z), each holding that set's `.txt` files. The folder path is hard coded in the first code cell, so change it to where you saved the data.

## How to run

```bash
python -m venv .venv
.venv\Scripts\activate        # on macOS or Linux use source .venv/bin/activate
pip install -r requirements.txt
```

Open `eeg_classification.ipynb` in Jupyter or VS Code and run the cells in order.

## Project structure

```
eeg_classification.ipynb   Loading, filtering, features, models, and evaluation
Project_Report.pdf         Final written report
requirements.txt
LICENSE                    MIT
```
