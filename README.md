![Netflix-logo-red-black-png](https://github.com/Deepubhatt/EDA-on-Netflix-Dataset/assets/139156800/f6414e3f-4f46-47bb-bf8d-9b4ac85c6f4c)

# 📊 Netflix Data Analysis (EDA)

This project performs **Exploratory Data Analysis (EDA)** on a Netflix movies and TV shows dataset using **Python**, **Pandas**, **NumPy**, and **Matplotlib**.  
The goal is to clean the data, understand content trends, and visualize key insights such as movie durations, genres, and release patterns.

---

## 📁 Dataset
- **Source**: Netflix Movies and TV Shows Dataset
- **File Used**: `netflix_dataset.csv`
- **Content Includes**:
  - Movies and TV Shows
  - Release Year
  - Duration
  - Rating
  - Genre
  - Country

---

## 🛠️ Technologies Used
- Python 3
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## 🔍 Steps Performed in EDA

### 1️⃣ Data Loading
- Loaded the CSV file using Pandas
- Checked dataset shape, columns, and basic info

### 2️⃣ Data Cleaning
- Converted column names to uppercase
- Filtered only **Movie** type content
- Cleaned the `duration` column and converted it into numeric format
- Removed missing and inconsistent values

### 3️⃣ Feature Engineering
- Created a new column `DURATION_INT` from the duration text
- Split and exploded genre data for better analysis

### 4️⃣ Data Visualization
- Histogram of movie durations
- Analysis of genre distribution
- Trends of movie releases over years

---

## 📈 Sample Visualization
- Movie Duration Distribution using Histogram
- Genre-wise content distribution
- Year-wise movie release trends

---

## 🧪 Sample Code Snippet
```python
movie_df = df[df['TYPE'] == 'Movie'].copy()
movie_df['DURATION_INT'] = movie_df['DURATION'].str.replace('min', '').astype(int)

plt.figure(figsize=(8,6))
plt.hist(movie_df['DURATION_INT'], bins=30, edgecolor='black')
plt.title("Distribution of Movie Durations")
plt.xlabel("Duration (minutes)")
plt.ylabel("Frequency")
plt.show()
