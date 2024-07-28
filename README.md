# Spotify Top 50 Tracks of 2020 Analysis

## Introduction

This project provides an in-depth analysis of the Spotify Top 50 Tracks of 2020 dataset. The goal is to practice data manipulation with Pandas, perform exploratory data analysis (EDA), and gain insights from the data.

## Objectives

The main objectives of this project are to:

- Load the Spotify Top 50 Tracks of 2020 dataset using Pandas.
- Clean the data by handling missing values, removing duplicate samples and features, and treating outliers.
- Perform exploratory data analysis to answer a series of questions about the dataset.

## Dataset

The dataset contains information about the top 50 tracks on Spotify in 2020. Each row represents a track and includes features such as the artist, album, track name, genre, and various audio features like danceability, energy, key, loudness, and tempo. The CSV file was added to the branch for easy viewing.

## Analysis Questions

The analysis aims to answer the following questions:

- What is the structure of the dataset (number of observations and features)?
- What are the categorical and numeric features in the dataset?
- Which artists or albums have more than one popular track?
- Who was the most popular artist and how many artists in total have their songs in the top 50?
- How many albums in total have their songs in the top 50?
- Which tracks have high or low danceability scores?
- Which tracks are particularly loud or quiet?
- Which track is the longest and which is the shortest?
- Which genre is the most popular and how many genres in total are represented in the top 50?
- Which features are strongly positively correlated, strongly negatively correlated, or not correlated?
- How do the danceability, loudness, and acousticness scores compare between Pop, Hip-Hop/Rap, Dance/Electronic, and Alternative/Indie genres?

## Observations from the Data

During the data cleaning process, we noticed an outlier in the `duration_ms` column for the track by Travis Scott. This track had a significantly higher duration compared to others. However, upon further investigation, we confirmed that the duration was valid and decided not to change it.

In the correlation analysis, we used specific threshold values to identify strongly positively correlated, strongly negatively correlated, and non-correlated features. These thresholds were chosen based on standard practices in statistical analysis. A correlation above 0.75 or below -0.75 is generally considered strong, while a correlation close to 0 indicates no linear relationship.

## Jupyter Notebook

The Jupyter notebook `Spotify.ipynb` contains all the code for this analysis. It includes functions for loading the data, cleaning it, and performing the exploratory data analysis. Each function is documented with comments explaining what it does.

To run the analysis, open the notebook in Jupyter and select `Cell -> Run All` from the menu.

## Results

The results of the analysis are presented in the form of code outputs and visualizations. They provide answers to the analysis questions and offer insights into the characteristics of the top 50 tracks on Spotify in 2020.

## Conclusion

This project demonstrates the power of data analysis in gaining insights from a dataset. By exploring the Spotify Top 50 Tracks of 2020 dataset, we can learn about the characteristics of popular music and discover interesting patterns and trends.
