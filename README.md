# Dataset Exploration & Preprocessing — Global Health & Life Expectancy

**Internship Task 1 | SWYNEX Technologies**

### Overview
This project explores and preprocesses the `healthexp` public health dataset (274 records from 1970–2020) to prepare features for predicting human life expectancy.

### Key Steps Performed
- **Exploratory Data Analysis (EDA):** Inspected data types, summary statistics, and verified zero missing values across all 274 records. Visualized healthcare spending (`Spending_USD`) vs. `Life_Expectancy` across countries—observing that Japan achieved the highest life expectancy (~84.7 years) with moderate spending, whereas the USA had the highest expenditure (Approx $11,859) with comparatively lower life expectancy.
- **Categorical Encoding:** Applied One-Hot Encoding (`pd.get_dummies`) to convert the categorical `Country` column into numerical binary indicators.
- **Feature Preparation & Scaling:** Separated predictors (`X`) from the target (`Life_Expectancy`), split the dataset into 80% training (219 samples) and 20% testing (55 samples), and applied `StandardScaler` exclusively on the training set to prevent data leakage.
