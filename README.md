# Predicting a Customer's Next Purchase in E-commerce

This project leverages Natural Language Processing (NLP) and frequency analysis of ordered products and purchase times to predict a customer's next purchase in an e-commerce setting. By analyzing historical purchase data, this system aims to build user profiles to provide personalized product recommendations.

## Table of Contents
- [Project Description](#project-description)
- [Methodology](#methodology)
- [File Descriptions](#file-descriptions)
- [Setup and Installation](#setup-and-installation)
- [Usage](#usage)
- [Dependencies](#dependencies)

## Project Description

The primary goal of this project is to predict the next product a customer will purchase. This is achieved by analyzing two key aspects of customer behavior: the products they purchase and the timing of their purchases. The project is divided into two main analyses:

1.  **Product Analysis:** This involves using NLP techniques to understand the semantic meaning of product names. By identifying the most frequently purchased items for each user, the system creates a user profile based on the topics derived from these products. This allows for recommendations of similar or related items.
2.  **Time Analysis:** This component analyzes the day of the week and the hour of the day when customers are most active. This information helps in understanding purchasing habits and categorizing users based on their shopping schedule.

By combining insights from both product and time analysis, the project builds a comprehensive user profile that can be used to generate accurate and personalized product recommendations, ultimately aiming to increase sales and improve customer satisfaction.

## Methodology

### Product Analysis (NLP & Topic Modeling)
The product analysis is primarily handled in `NLP_exercise.py` and `user_profile.py`.

*   **Feature Extraction:** The system identifies the top 10 most frequently purchased products for each user.
*   **NLP Processing:** Using the `TextBlob` library, it extracts definitions for the identified product names.
*   **Topic Modeling:** Latent Dirichlet Allocation (LDA) is applied to the collection of product definitions for a user. This is an unsupervised machine learning technique that clusters the words into topics.
*   **User Profiling:** The most prominent topic derived from the user's favorite products is assigned as their "profile name" (e.g., 'organic', 'meatperson').

### Time Analysis
The time analysis is conducted in `analysis_on_time.py`.

*   **Frequency Analysis:** The script analyzes the `order_dow` (day of week) and `order_hour_of_day` columns from the orders data for each user.
*   **Purchase Habit Identification:** Based on this frequency analysis, users are categorized into groups such as "early week shopper," "weekend shopper," "early bird shopper," or "night owl shopper."

## File Descriptions

*   `NLP_exercise.py`: Contains the core logic for analyzing product names using NLP, extracting definitions, and experimenting with topic modeling.
*   `analysis_on_time.py`: Includes code for analyzing the temporal patterns (day and hour) of customer purchases.
*   `user_profile.py`: The main script that integrates product and time analysis to build and save comprehensive user profiles.
*   `instacart.py`: A script for initial data exploration and understanding the relationships between different data files.
*   `instacart_analysis.py` & `instacart_analysis_sep12.py`: Additional scripts for deeper data analysis and preparation.
*   `topic_modeling.py`: An experimental script focused solely on implementing LDA topic modeling.

## Setup and Installation

To run this project, you will need to have Python 2 installed, along with the necessary libraries.

**1. Clone the repository:**
```bash
git clone <your-repository-url>
cd <your-project-directory>
