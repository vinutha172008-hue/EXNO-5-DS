# EXNO-5-DS-DATA VISUALIZATION USING MATPLOT LIBRARY

# Aim:
  To Perform Data Visualization using matplot python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:

 ```

import pandas as pd
import matplotlib.pyplot as plt

# Read the Titanic dataset
df = pd.read_csv("titanic_dataset.csv")

# Display the dataset
print(df.head())

# 1. Bar Chart - Survival Count
plt.figure(figsize=(6,4))
df["Survived"].value_counts().plot(kind="bar")
plt.title("Survival Count")
plt.xlabel("Survived")
plt.ylabel("Number of Passengers")
plt.show()
# 2. Histogram - Age Distribution
plt.figure(figsize=(6,4))
plt.hist(df["Age"].dropna(), bins=20)
plt.title("Age Distribution")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()
# 3. Pie Chart - Gender Distribution
plt.figure(figsize=(6,4))
df["Sex"].value_counts().plot(kind="pie",
                              autopct="%1.1f%%")
plt.title("Gender Distribution")
plt.ylabel("")
plt.show()
# 4. Scatter Plot - Age vs Fare
plt.figure(figsize=(6,4))
plt.scatter(df["Age"], df["Fare"])
plt.title("Age vs Fare")
plt.xlabel("Age")
plt.ylabel("Fare")
plt.show()
# 5. Box Plot - Age Distribution
plt.figure(figsize=(6,4))
plt.boxplot(df["Age"].dropna())
plt.title("Age Distribution using Box Plot")
plt.ylabel("Age")
plt.show()

# 6. Line Plot - Passenger Count by Age
age_count = df["Age"].value_counts().sort_index()

plt.figure(figsize=(6,4))
plt.plot(age_count.index, age_count.values)
plt.title("Passenger Count by Age")
plt.xlabel("Age")
plt.ylabel("Passenger Count")
plt.show()

# 7. Bar Chart - Survival by Gender
survival_gender = df.groupby("Sex")["Survived"].sum()

plt.figure(figsize=(6,4))
survival_gender.plot(kind="bar")
plt.title("Survival by Gender")
plt.xlabel("Gender")
plt.ylabel("Number of Survivors")
plt.show()
```
# Output:


<img width="688" height="706" alt="Screenshot 2026-12-08 204100" src="https://github.com/user-attachments/assets/8d8ea248-dfa1-4204-a7dd-2836dbb57fd7" />

<img width="680" height="382" alt="Screenshot 2026-12-08 204105" src="https://github.com/user-attachments/assets/ee71aedf-a917-4eb3-9fc2-b08a246a2f0a" />

<img width="392" height="322" alt="Screenshot 2026-12-08 204109" src="https://github.com/user-attachments/assets/c00fe6fd-7d48-4f50-82b3-0c24f48b0300" />

<img width="595" height="396" alt="Screenshot 2026-12-08 204114" src="https://github.com/user-attachments/assets/16bc1707-aa7b-4808-bac6-9d4cc8d18274" />

<img width="655" height="386" alt="Screenshot 2026-12-08 204118" src="https://github.com/user-attachments/assets/687f8085-6c92-4d5e-88be-939e05df41ee" />


<img width="667" height="395" alt="Screenshot 2026-12-08 204123" src="https://github.com/user-attachments/assets/f7f238eb-6f3a-4b66-acca-599eda62df33" />


<img width="782" height="452" alt="Screenshot 2026-12-08 204128" src="https://github.com/user-attachments/assets/ee7abade-dbba-4bc2-a93b-7bb8957820ad" />



# Result:
  Performing Data Visualization using matplot python library was successfully completed
