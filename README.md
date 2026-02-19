🎬 Netflix Content Intelligence & Classification System

📌 Project Overview

This project analyzes Netflix content data and builds a machine learning model to classify content as Movie or TV Show based on engineered features.

The objective is to demonstrate a complete data science pipeline including:
	•	Data cleaning
	
	•	Feature engineering
	
	•	Exploratory analysis
	
	•	Model training
	
	•	Model evaluation
	
	•	Interpretation

⸻

🧠 Dataset Features Used
	•	Release_Year
	
	•	Duration_int (extracted numeric duration)
	
	•	Content_Age

⸻

⚙️ Feature Engineering
	•	Extracted numeric values from duration text (e.g., “90 min” → 90)
	
	•	Created content age feature using:
	
Content_Age = Current_Year - Release_Year

⸻

🤖 Machine Learning Model

Model Used:
	•	Random Forest Classifier

Target:
	•	Category (Movie = 0, TV Show = 1)

⸻

📊 Model Performance

Accuracy: 99.74%


Confusion Matrix:


[[1070    3]

 [   1  482]]
 


⸻

🔍 Key Insight

The model achieved very high accuracy because the Duration feature strongly separates Movies and TV Shows:

	•	Movies → Duration in minutes (e.g., 90, 120)
	
	•	TV Shows → Duration in seasons (e.g., 1, 2, 3)

Feature importance analysis confirmed that Duration_int is the dominant predictive feature.

⸻

🚀 Technologies Used
	•	Python
	
	•	Pandas
	
	•	NumPy
	
	•	Scikit-learn
	
	•	Matplotlib
	
	•	VS Code

⸻

📈 What This Project Demonstrates
	•	Real-world debugging skills
	
	•	Correct handling of date formats
	
	•	Feature engineering
	
	•	Target encoding
	
	•	Model evaluation
	
	•	Interpretation of ML results

⸻

🎯 Next Improvements
	•	Add more engineered features
	
	•	Encode country and rating
	
	•	Build interactive dashboard (Streamlit)
	
	•	Deploy model

⸻
