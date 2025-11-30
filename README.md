# Netflix Data Cleaning, Analysis, and Visualization

A comprehensive data science project that cleans, analyzes, and visualizes Netflix content data to uncover insights about the streaming platform's catalog.

## 📊 Project Overview

This project explores Netflix's content library using Python data science tools. The analysis includes:

- **Data Cleaning**: Handling missing values, removing duplicates, and converting data types
- **Exploratory Data Analysis**: Understanding content distribution, trends, and patterns
- **Visualization**: Creating insightful charts and word clouds

## 📁 Dataset

The dataset (`netflix1.csv`) contains information about Netflix titles including:

| Column | Description |
|--------|-------------|
| show_id | Unique identifier |
| type | Movie or TV Show |
| title | Title of the content |
| director | Director name |
| country | Country of origin |
| date_added | Date added to Netflix |
| release_year | Year of release |
| rating | Content rating (PG-13, TV-MA, etc.) |
| duration | Length (minutes for movies, seasons for TV shows) |
| listed_in | Genre categories |

## 🔑 Key Findings

- Analysis of content distribution between Movies and TV Shows
- Identification of popular genres across the catalog
- Trends in content additions over time
- Top directors and countries contributing content
- Content rating distributions

## 🛠️ Installation

1. Clone the repository:
```bash
git clone https://github.com/yashkohinkar/Netflix-Data-Cleaning-Analysis-and-Visualization.git
cd Netflix-Data-Cleaning-Analysis-and-Visualization
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install the required packages:
```bash
pip install -r requirements.txt
```

## 🚀 Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook Netflix_Data_Analysis.ipynb
```

2. Run all cells to see the complete analysis and visualizations.

## 📦 Dependencies

- pandas
- numpy
- matplotlib
- seaborn
- wordcloud

## 📈 Visualizations

The project includes various visualizations:
- Bar plots for content type distribution
- Time series analysis of content additions
- Word clouds for genre analysis
- Rating distribution charts
- Country-wise content production analysis

## 📄 Files

| File | Description |
|------|-------------|
| `Netflix_Data_Analysis.ipynb` | Main Jupyter notebook with all analysis |
| `netflix1.csv` | Netflix dataset |
| `Netflix_Data_Analysis_Report.pptx` | Presentation report |
| `requirements.txt` | Python dependencies |

## 🔮 Future Improvements

- Feature Engineering (genre count, duration extraction)
- Machine Learning models for content recommendations
- Interactive dashboards for detailed exploration
- Geographic visualizations of content production

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

Yash Kohinkar

---

⭐ Star this repository if you found it helpful!
