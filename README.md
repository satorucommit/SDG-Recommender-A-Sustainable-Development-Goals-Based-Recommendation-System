# SDG Recommender System

A comprehensive recommendation engine for Sustainable Development Goals (SDG) content, including products, actions, and articles related to the 17 SDG goals.

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [Installation](#installation)
- [Usage](#usage)
- [Methodology](#methodology)
- [Results](#results)
- [Future Improvements](#future-improvements)
- [License](#license)

## 📖 Overview

This project implements a recommender system for Sustainable Development Goals (SDG) content. The system analyzes user interactions with SDG-related content and provides personalized recommendations to help users discover relevant materials that align with their interests in sustainable development initiatives.

## 🌟 Features

- **Content-Based Filtering**: Recommends similar items based on textual content analysis
- **Collaborative Filtering**: Provides recommendations based on user behavior patterns
- **Data Visualization**: Comprehensive analysis of SDG content and user interactions
- **Model Evaluation**: Performance assessment using RMSE metric
- **Interactive Jupyter Notebook**: Easy-to-follow implementation with detailed explanations

## 📊 Dataset

The system uses three main datasets:

1. **Items Dataset** (`sdg_items.csv`): Contains 200 SDG-related items including products, actions, and articles
   - Fields: item_id, title, content_type, sdg_goal, sdg_number, category, description, tags, author, publication_date, language, popularity_score, avg_rating, views

2. **Users Dataset** (`sdg_users.csv`): Contains 50 users with demographic information
   - Fields: user_id, age_group, location, occupation, interests, registration_date

3. **Interactions Dataset** (`sdg_interactions.csv`): Contains 1351 user-item interactions with ratings
   - Fields: user_id, item_id, rating, timestamp

## 🛠️ Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/sdg-recommender-system.git
   cd sdg-recommender-system
   ```

2. Install required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

3. Run the Jupyter notebook:
   ```bash
   jupyter notebook SDG_based_RS.ipynb
   ```

## ▶️ Usage

1. Open the Jupyter notebook `SDG_based_RS.ipynb`
2. Execute the cells sequentially to:
   - Load and explore the datasets
   - Train the recommendation models
   - Generate recommendations
   - Evaluate model performance

## 🧠 Methodology

### Content-Based Filtering
- Uses TF-IDF vectorization to convert item text features into numerical representations
- Calculates cosine similarity between items to find similar content
- Recommends items similar to those a user has previously engaged with

### Collaborative Filtering
- Implements user-based collaborative filtering
- Calculates user similarity using cosine similarity on rating patterns
- Recommends items that similar users have rated highly

### Evaluation
- Uses Root Mean Square Error (RMSE) to evaluate prediction accuracy
- Splits data into training and test sets for unbiased evaluation

## 📈 Results

The recommender system successfully:
- Analyzes patterns in SDG content consumption
- Provides relevant recommendations for users
- Demonstrates practical applicability for SDG content discovery

## 🔮 Future Improvements

1. **Hybrid Approach**: Combine content-based and collaborative filtering for better recommendations
2. **Deep Learning**: Implement neural collaborative filtering for improved accuracy
3. **Real-time Updates**: Add functionality for continuous learning from new interactions
4. **User Profiling**: Incorporate user demographic information for personalization
5. **Cold Start Problem**: Develop strategies for new users/items with no interaction history

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Data generated for educational purposes related to Sustainable Development Goals
- Inspired by recommender systems used in e-learning and content platforms