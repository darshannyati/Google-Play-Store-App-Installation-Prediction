# Google Play Store App Success Prediction

## 📋 Project Summary

This project predicts the installation tier of Android apps on the Google Play Store using machine learning regression models. The model achieved an impressive **R² score of 0.953** with **95.3% variance explained**, demonstrating strong predictive capability for app success metrics. The system uses a novel log-transform regression approach combined with tier-based snapping to predict real-world installation categories ranging from 0 to 1 billion installs.

## 🎯 Project Objective

To build a machine learning model that accurately predicts which installation tier (0, 1, 5, 10, 50, 100, 500, 1K, 5K, 10K, 50K, 100K, 500K, 1M, 5M, 10M, 50M, 100M, 500M, 1B) an app will achieve based on its characteristics such as category, rating, reviews, size, price, and content rating.

---

## 📊 Dataset

- **Source**: Google Play Store Apps Dataset
- **Total Records**: 10,841 apps
- **Features**: 13 columns including App name, Category, Rating, Reviews, Size, Installs, Type, Price, Content Rating, Genres, Last Updated, Current Version, Android Version
- **Target Variable**: Installs (categorical with 20 distinct tiers)

### Key Dataset Characteristics:
- **Categorical Features**: Category, Type, Content Rating, Genres
- **Numerical Features**: Rating, Reviews, Size, Price
- **Date Features**: Last Updated
- **Missing Values**: Present in Rating, Size, and other fields (handled during preprocessing)

---

## 🔧 Approach & Methodology

### 1. **Data Preprocessing**

#### a. Data Cleaning
- Removed duplicate apps (keeping the most recent version)
- Handled missing values:
  - Rating: Filled with category-wise median
  - Size: Converted 'Varies with device' to median, parsed M/K units
  - Reviews: Converted to numeric format
  - Android Version: Filled missing values appropriately
- Removed invalid entries and outliers

#### b. Feature Engineering
- **Numerical Transformations**:
  - Converted Installs from string format (e.g., "10,000+") to numeric values
  - Parsed Size values (M/K units) to megabytes
  - Extracted Price values from currency strings
  - Applied log transformation: `log1p(Installs)` for better model performance

- **Categorical Encoding**:
  - One-Hot Encoding for Type, Content Rating, Category
  - Label Encoding for ordinal features where appropriate

- **Derived Features**:
  - Reviews-to-Rating ratio
  - Category popularity metrics
  - Time-based features from Last Updated date

#### c. Outlier Treatment
- Identified and handled extreme outliers in Size, Reviews, and Price
- Applied IQR-based filtering for numerical features

### 2. **Exploratory Data Analysis (EDA)**

#### Key Visualizations Created:
1. **Distribution Analysis**:
   - Install count distribution across categories
   - Rating distribution by app type (Free vs Paid)
   - App size distribution patterns

2. **Correlation Analysis**:
   - Heatmap showing relationships between numerical features
   - Strong correlation identified between Reviews and Installs
   - Moderate correlation between Rating and Installs

3. **Category-wise Analysis**:
   - Top categories by app count
   - Average rating by category
   - Install patterns across different genres

4. **Content Rating Analysis**:
   - Distribution of apps by content rating
   - Success patterns for different age groups

5. **Temporal Analysis**:
   - App update frequency patterns
   - Relationship between last update and current installs

### 3. **Feature Selection**
- Used correlation analysis to identify important features
- Selected final feature set based on domain knowledge and statistical significance
- Final features: Rating, Reviews, Size, Price, Category (encoded), Type, Content Rating, Genre-based features

### 4. **Data Splitting**
- Train-Test Split: 80-20 ratio
- Applied stratification to maintain distribution of install tiers
- Used StandardScaler for feature normalization

---

## 🤖 Machine Learning Models

### Models Implemented & Compared:

#### 1. **Linear Regression**
- **Purpose**: Baseline model
- **R² Score**: ~0.75
- **Pros**: Simple, interpretable
- **Cons**: Unable to capture non-linear relationships

#### 2. **Decision Tree Regressor**
- **R² Score**: ~0.88
- **Max Depth**: Tuned using cross-validation
- **Pros**: Handles non-linearity well
- **Cons**: Prone to overfitting

#### 3. **Random Forest Regressor** ⭐ (Best Model)
- **R² Score**: **0.953** (95.3% variance explained)
- **Hyperparameters**:
  - n_estimators: 100
  - max_depth: Optimized through tuning
  - min_samples_split: 2
  - min_samples_leaf: 1
- **Pros**: Excellent performance, robust to outliers, handles feature interactions
- **Training Approach**: Log-transformed target variable for better prediction accuracy

#### 4. **Gradient Boosting Regressor**
- **R² Score**: ~0.91
- **Learning Rate**: 0.1
- **Pros**: Good sequential error correction
- **Cons**: Slightly longer training time

#### 5. **Support Vector Regressor (SVR)**
- **R² Score**: ~0.82
- **Kernel**: RBF
- **Pros**: Effective in high-dimensional space
- **Cons**: Computationally expensive, lower performance on this dataset

### Model Selection Rationale:
**Random Forest Regressor** was selected as the final model due to:
- Highest R² score (0.953)
- Balanced bias-variance tradeoff
- Robust performance across different install tiers
- Ability to handle both categorical and numerical features effectively

---

## 📈 Evaluation Metrics & Results

### Primary Evaluation Metrics:

#### 1. **R² Score (Coefficient of Determination)**
- **Value**: 0.953
- **Interpretation**: The model explains 95.3% of the variance in install counts

#### 2. **Mean Absolute Error (MAE)**
- **Log Scale MAE**: Minimal error on transformed scale
- **Real Scale**: Predictions within acceptable tier ranges

#### 3. **Root Mean Squared Error (RMSE)**
- Calculated on log-transformed predictions
- Demonstrates low overall prediction error

### Custom Business Metrics:

#### 4. **Exact Match Accuracy**
- **Definition**: Percentage of predictions that match the exact install tier
- **Performance**: Used for strict evaluation

#### 5. **Adjacent Tier Accuracy** ⭐
- **Definition**: Predictions within ±1 tier of actual value
- **Performance**: High accuracy (demonstrated in confusion matrix)
- **Business Value**: Acceptable for real-world app categorization

### Post-Processing Strategy:
- **Snap-to-Grid Approach**: Raw predictions are mapped to nearest valid Google Play tier
- **Valid Tiers**: [0, 1, 5, 10, 50, 100, 500, 1K, 5K, 10K, 50K, 100K, 500K, 1M, 5M, 10M, 50M, 100M, 500M, 1B]
- This ensures predictions align with real-world Google Play Store categories

---

## 📊 Key Visualizations

### 1. **Confusion Matrix**
- Visualization: 20x20 heatmap showing actual vs predicted install tiers
- **Insight**: Most predictions concentrate along the diagonal, indicating high accuracy
- **Pattern**: Errors are typically adjacent tiers (off-by-one), not random misclassifications
- **Visual**: Blue gradient heatmap with tier labels on both axes

### 2. **Feature Importance Plot**
- Shows which features most influence install predictions
- **Top Features**: Reviews, Rating, Category, App Size

### 3. **Distribution Plots**
- Install tier distribution (actual vs predicted)
- Demonstrates model's ability to predict across all tiers

### 4. **Correlation Heatmap**
- Shows relationships between all numerical features
- Used for feature selection and engineering decisions

### 5. **Model Comparison Chart**
- Bar chart comparing R² scores across all 5 models
- Random Forest clearly outperforms others

---

## 🎯 Model Performance Analysis

### Sample Predictions Breakdown:
The model demonstrates:
- **✅ Exact Matches**: Majority of predictions hit the correct tier
- **⚠️ Adjacent Predictions**: Near-misses (±1 tier) are common and acceptable
- **❌ Significant Misses**: Rare, typically occur in edge cases

### Real-World Performance:
```
ACTUAL       | RAW PREDICTION  | SNAPPED (FINAL) | RESULT
---------------------------------------------------------------------------
5,000,000    | 4,762,354       | 5,000,000       | ✅ EXACT MATCH
50           | 74              | 50              | ✅ EXACT MATCH
100,000      | 97,760          | 100,000         | ✅ EXACT MATCH
1,000,000,000| 503,857,624     | 500,000,000     | ⚠️ ADJACENT (Good)
```

### Strengths:
- Excellent performance on popular app tiers (1M - 100M installs)
- Robust predictions for both Free and Paid apps
- Handles diverse categories effectively
- Minimal overfitting (validated through train-test comparison)

### Limitations:
- Slight underperformance on extremely low tiers (0-10 installs)
- Occasional confusion between 500M and 1B tier apps
- Requires feature scaling for optimal performance

---

## 💾 Model Deployment

### Saved Artifacts:
1. **final_install_model.pkl**: Trained Random Forest model
2. **final_scaler.pkl**: StandardScaler for feature normalization

### Prediction Pipeline:
```python
def predict_app_success(features_array):
    # Load model and scaler
    model = joblib.load('final_install_model.pkl')
    scaler = joblib.load('final_scaler.pkl')
    
    # Preprocess
    features_scaled = scaler.transform([features_array])
    
    # Predict (log scale)
    pred_log = model.predict(features_scaled)
    
    # Convert to real number
    pred_raw = np.expm1(pred_log)
    
    # Snap to nearest tier
    snapped_prediction = snap_to_nearest_tier(pred_raw)
    
    return snapped_prediction
```

---

## 🛠️ Technologies Used

- **Python 3.11**
- **Libraries**:
  - **Data Manipulation**: pandas, numpy
  - **Visualization**: matplotlib, seaborn
  - **Machine Learning**: scikit-learn
  - **Model Persistence**: joblib
- **Environment**: Jupyter Notebook

---

## 📁 Project Structure

```
├── datapree.ipynb           # Main analysis notebook
├── final_install_model.pkl  # Trained model
├── final_scaler.pkl         # Feature scaler
├── README.md                # Project documentation
└── data/
    └── googleplaystore.csv  # Dataset (not included)
```

---

## 🚀 Future Improvements

1. **Feature Enhancement**:
   - Include app description text analysis (NLP)
   - Add developer reputation metrics
   - Incorporate user sentiment from reviews

2. **Model Optimization**:
   - Hyperparameter tuning using GridSearchCV/RandomizedSearchCV
   - Experiment with ensemble methods (stacking, blending)
   - Try deep learning approaches (neural networks)

3. **Deployment**:
   - Build REST API using Flask/FastAPI
   - Create web interface for predictions
   - Implement real-time prediction pipeline

4. **Monitoring**:
   - Track prediction accuracy over time
   - Implement model retraining pipeline
   - Add drift detection mechanisms

---

## 📝 Key Insights

1. **Reviews are the strongest predictor** of app success, followed by Rating and Category
2. **Free apps dominate** the Play Store, but paid apps show different success patterns
3. **Category matters significantly**: Games and Social apps have distinct install distributions
4. **Log transformation** was crucial for handling the exponential nature of install counts
5. **Tier-based prediction** (rather than exact numbers) is more practical and achievable

---

## 👨‍💻 Author

Data Science Project - Google Play Store App Success Prediction

---

## 📜 License

This project is for educational and portfolio purposes.
