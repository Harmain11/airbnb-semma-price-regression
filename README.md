# Airbnb SEMMA Price Regression

## Overview  
This notebook applies the SEMMA (Sample, Explore, Modify, Model, Assess) framework to build a multiple linear regression model that predicts Airbnb nightly prices in a single city. The model focuses on transparency and interpretability over complexity, using Inside Airbnb data to understand key factors influencing rental prices.

## Features  
- Data sampling, cleaning, and preprocessing aligned with SEMMA methodology  
- Handling of missing values and outliers for improved model accuracy  
- Log-transformation of price to reduce skewness  
- Exploratory data analysis with visualizations on key variables such as price distributions and room types  
- Construction and evaluation of a multiple linear regression model  
- Discusses implications of findings for Airbnb hosts and platform transparency  

## Tech Stack  
- Python  
- Jupyter Notebook / Google Colab  
- Libraries: pandas, numpy, matplotlib, scikit-learn  

## How to Use  
1. Place or upload the `listings.csv`, `neighbourhoods.csv`, and `reviews.csv` files from Inside Airbnb in the working directory.  
2. Open the notebook in Jupyter or Google Colab.  
3. Run all cells step-by-step from data loading to model assessment.  
4. Follow markdown explanations for guidance through the SEMMA framework stages.  

## Status  
This notebook is organized for clear presentation and easy understanding on GitHub, emphasizing reproducibility and professional reporting of an Airbnb price regression analysis.