# Detailed Solution Document

This document details my solution from start to finish

## Followed Steps

0. Project Setup 

    0.0 Git init

    0.1 uv setup

    0.2 kaggle cli auth and data download

1. Understand the problem

2. Read-only EDA

    2.1 Missing Values

    2.2 Duplicates

    2.3 Inconsistent & Invalid Values

    2.4 Target Distribution

    2.5 Categories Cardinalities
    
    2.6 Features Mutual Information Ranking

3. Lock Cross-Validation Scheme

4. Baseline

5. Experiment

    5.1. Defining custom cross validation and custom scorer (log-RMSE) functions

6. Improve

7. Ensemble

8. Finalize