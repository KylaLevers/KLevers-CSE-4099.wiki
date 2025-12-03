# Repository Overview
This GitHub repository contains the code and results from a semester-long independent study, CSE 4099, that analyzes the data taken from the Engineering Student Preferences in Navigation Situational Judgement Inventory (E-SPIN SJI) using machine learning models. 

Below is a list of the branches in the repository and a description of their contents.

## Data_Cleaning Branch
This branch contains the Python code to preprocess the data. The data is cleaned to ensure there are no null values or incorrect entries. After this, all student responses are converted from their original format, text responses representing a student's most or least likely response to the given scenario, to a numerical representation of either -1 (least likely response), 0 (neutral/not selected response), and 1 (most likely response). Lastly, the demographics columns are one-hot encoded to the dataset.

## Data_Visualization Branch
This branch contains data visualizations of student responses to scenario questions and demographic questions such as gender or neurodiversity which helps you get a better understanding of the data set. 

## Modeling Branch
This branch houses the Python scripts that contain the logistic regression model. 

## Sample_Code_From_Matt Branch
This branch has sample coding examples from Dr. Matthew Lamoureux, the independent study advisor.