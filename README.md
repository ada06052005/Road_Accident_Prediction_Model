# Statistical Modeling of Road Accident Severity Across India
📌 Overview
This project analyzes the key factors influencing **road accident severity in India** using statistical techniques. The study combines exploratory analysis, Chi-Square tests, and Binary Logistic Regression to identify factors associated with serious and minor injuries.
The analysis focuses on roadway conditions, environmental factors, driver characteristics, vehicle-related factors, and risky driving behaviors that may contribute to accident severity.

📊 Dataset
Source: Kaggle – Road Accident Severity in India
Time Period: 2017–2022
Observations: 12,316 accident records
Features: 16
Target Variable: Accident Severity
Binary Outcome: 0 = Minor Injury, 1 = Serious Injury

The dataset contains information related to road conditions, light and weather conditions, collision type, number of vehicles, casualties, and other accident characteristics.

🔬 Methodology
 1. Chi-Square Test

Chi-Square tests were used to identify significant associations between accident severity and categorical variables.

Significant associations were observed with:
 Driver Age
 Light Conditions
 Weather Conditions
 Type of Vehicle

 2. Binary Logistic Regression

Binary Logistic Regression was used to examine the factors influencing the probability of a serious injury.

The model considered multiple accident-related explanatory variables while testing important assumptions such as independence of observations, absence of multicollinearity, influential outliers, and adequate sample size.

 📈 Key Findings

Poor visibility, particularly **darkness without lighting**, increases the likelihood of serious injury.
**Adverse weather conditions** are significantly associated with higher injury severity.
Drivers under 18 and over 51 years showed higher odds of serious injury.
Risky behaviors such as **overspeeding, overloading, and overtaking** contribute substantially to accident severity.
Steep road gradients and a higher number of casualties are associated with increased injury severity.

 🛠️ Technologies & Libraries

* Python
* R / RStudio
* Pandas
* NumPy
* SciPy
* Matplotlib
* Seaborn
* Statistical Analysis
* Logistic Regression

🚀 Future Scope

Future work can incorporate real-time vehicle movement data, toll plaza records, surveillance camera data, and continuously updated accident records.

Such an approach could help identify accident hotspots, sharp turns, and congested intersections, supporting a shift from reactive traffic management toward **preventive and data-driven road safety strategies**.

