# 🕸️ Web Scraping Indian Company Reviews

This project focuses on **web scraping company reviews from [AmbitionBox](https://www.ambitionbox.com/)** — a popular platform for company ratings and reviews in India.  
It extracts data such as **company name, rating, and total review count**, then cleans and stores the information into a CSV file for further analysis.

---

## 📌 Project Overview

The goal of this project is to collect structured data on Indian companies’ performance and employee satisfaction metrics.  
This dataset can be useful for:
- Analyzing company reputation trends,
- Comparing ratings across industries,
- Building dashboards or data-driven insights.

---

## 🧠 Features

- Scrapes company **name**, **rating**, and **review count** from AmbitionBox.  
- Cleans and standardizes the collected data.  
- Stores the final dataset in **CSV format** for easy use in analytics tools.  
- Built as a single **Jupyter Notebook (`.ipynb`)** for clarity and reproducibility.

---

## ⚙️ Tech Stack

- **Python**
- **BeautifulSoup** – HTML parsing  
- **Requests** – sending HTTP requests  
- **Pandas** – data cleaning and storage  

---

## 🧩 Project Structure

```
web-scraping-ambitionbox/
│
├── ambitionbox_scraper.ipynb   # Main notebook for scraping and cleaning
├── data/
│   └── company_reviews.csv      # Output file
├── README.md                    # Project documentation
└── requirements.txt             # Python dependencies (optional)
```

---

## 🚀 How to Run

1. **Clone this repository**
   ```bash
   git clone https://github.com/yourusername/web-scraping-ambitionbox.git
   cd web-scraping-ambitionbox
   ```

2. **Install dependencies**
   ```bash
   pip install requests beautifulsoup4 pandas
   ```

3. **Run the Jupyter notebook**
   ```bash
   jupyter notebook ambitionbox_scraper.ipynb
   ```

4. The cleaned data will be saved as:
   ```
   /data/company_reviews.csv
   ```

---

## 📊 Output Example

| Company Name     | Rating | Review Count |
|------------------|--------|---------------|
| TCS              | 3.9    | 34,567        |
| Infosys          | 3.8    | 28,453        |
| Accenture        | 4.1    | 19,230        |

---

## 🚧 Future Enhancements

- Add more data fields such as:
  - Company size  
  - CEO approval rating  
  - Review snippets or summaries  
- Implement **pagination** and **proxy rotation** for larger-scale scraping.  
- Schedule regular scraping runs for updated insights.

---

## ⚠️ Disclaimer

This project is intended for **educational and research purposes only**.  
Please ensure compliance with AmbitionBox’s [Terms of Service](https://www.ambitionbox.com/terms) before running large-scale or automated scraping.

---

## 🧑‍💻 Author

**Nilesh Gorai**  
📧 nileshgorai97@gmail.com  
💼 [LinkedIn or GitHub Profile](https://github.com/nileshgorai-byte)
