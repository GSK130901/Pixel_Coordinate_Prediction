# Pixel Coordinate Prediction(Supervised Regression)
Using Deep Learning techniques, predict the coordinates (x,y) of a pixel which has a value of 255 for 1 pixel in a given 50x50 pixel grayscale image and all other pixels are 0. You may generate a  dataset as required for solving the 
problem. Please explain your rationale behind dataset choices. 

## Problem
Predict the (x, y) coordinate of a single bright pixel
in a 50x50 grayscale image using deep learning.

## Approach
1. Generate synthetic dataset with one bright pixel per image.
2. Normalize image values.
3. Normalize coordinates between 0 and 1.
4. Train a lightweight CNN for regression.
5. Evaluate using MSE and MAE.
6. Plot training curves and prediction comparison.

## Rationale behind dataset choices

- Total possible positions: 50 × 50 = 2500.
- Generated 10,000 samples to ensure good coverage.
- Pixel location selected uniformly at random.
- Ensures no positional bias.
- Images normalized to [0,1].
- Coordinates normalized to [0,1] for stable regression.

## Installation

pip install -r requirements.txt

## Run

Open notebook.ipynb and run all cells.

## Dependencies
- numpy
- matplotlib
- scikit-learn
- tensorflow

## Results
- Very low MSE
- Accurate coordinate prediction
- Ground truth vs predicted plots included
