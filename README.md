# 🎬 Netflix Content Analysis (EDA Project)

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on Netflix's content dataset to uncover insights about content distribution, growth trends, and global strategy.

The goal is to understand:

* How Netflix content has evolved over time
* What type of content dominates the platform
* Which countries and genres drive content production

---

## 📖 Story Behind the Data

Over the past decade, Netflix has transformed from a US-based streaming platform into a global content powerhouse.
This project explores how Netflix’s content strategy has evolved—shifting from localized production to globally diverse content.

By analyzing trends in content growth, genre distribution, and country-wise contributions, we uncover the strategic direction Netflix is taking in the competitive streaming industry.

---

## 📊 Dataset

This dataset contains information about Netflix movies and TV shows including title, genre, release year, and country of production.

---

## 📊 Key Metrics

- Total Titles: ~8800+  
- Movies: ~69.6%  
- TV Shows: ~30.4%  
- Top Country: United States  
- Second Largest Market: India  
- Most Common Genre: International Movies  

---

## 📂 Project Structure

```
netflix-EDA/
│
├── data/
│   └── netflix_titles.csv
│
├── notebooks/
│   └── netflix_eda.ipynb
│
├── images/
│   ├── content_growth.png
│   ├── movies_vs_tvshows.png
│   ├── top_countries.png
│   ├── top_genres.png
│
├── README.md
└── requirements.txt
```

---

## ▶️ How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/SpikerNiKS/netflix-EDA.git
cd netflix-EDA
```

---

### 2. Create Virtual Environment (Recommended)

**For Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**For Mac/Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

---

### 5. Run the Analysis

* Open: `notebooks/netflix_eda.ipynb`
* Run all cells step-by-step to reproduce the analysis

---

## 📌 Notes

* Ensure Python 3.8+ is installed
* Dataset is already included in the `data/` folder
* All generated visualizations will be saved in the `images/` directory

---

## 🛠️ Tools & Technologies

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## 📊 Key Insights

### 📈 Content Growth Over Time

* Netflix experienced rapid growth in content additions after **2015–2016**
* Indicates a strategic shift toward aggressive global expansion and increased content investment

![Content Growth](images/content_growth.png)

---

### 🎬 Movies vs TV Shows

* Movies dominate the platform (~69.6%), indicating Netflix prioritizes scalable, faster-to-produce content over long-term series investments

![Movies vs TV Shows](images/movies_vs_tvshows.png)

---

### 🌍 Top Content Producing Countries

* The United States leads by a significant margin
* India ranks **#2**, highlighting Netflix’s aggressive expansion into high-growth international markets
* Strong presence of globally distributed content production

![Top Countries](images/top_countries.png)

---

### 🎭 Genre Distribution

* **International Movies** dominate the catalog, followed by **Dramas** and **Comedies**
* Reflects Netflix’s focus on globally diverse and widely engaging content formats

![Top Genres](images/top_genres.png)

---

## 📌 Business Recommendations

* 📈 Increase investment in International content to strengthen global market presence
* 🎭 Focus on high-performing genres like Drama and Comedy to maximize engagement
* 🌍 Expand content production in emerging markets similar to India
* 🎬 Maintain movie-heavy strategy for scalability while selectively investing in high-quality TV series

---

## 🧠 Conclusion

Netflix's content strategy shows:

* A strong shift toward **global expansion**
* Heavy investment in **international and diverse content**
* Dominance of **movies over TV shows**
* Focus on **widely appealing genres like Drama and Comedy**

---

## 🧠 Skills Demonstrated

- Data Cleaning & Preprocessing  
- Exploratory Data Analysis (EDA)  
- Data Visualization  
- Feature Engineering  
- Business Insight Generation  
- Storytelling with Data  

---

## 🚀 Future Improvements

* Build an interactive dashboard using Streamlit
* Perform sentiment analysis on content
* Compare Netflix with other streaming platforms
* Integrate live movie data using APIs (e.g., TMDB)

---

## 👤 Author

**Nikhil Darade**

* GitHub: https://github.com/SpikerNiKS
* Kaggle: https://kaggle.com/nikhilanalytics03

---

## ⭐ If you like this project

Give it a star on GitHub!
