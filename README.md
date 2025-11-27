# 🏡 Airbnb-Data-Web-Scraping

A **Python-based web scraping and data analysis project** that extracts **Airbnb listing data** from the Airbnb website.  
The project uses **BeautifulSoup, Requests, NumPy, and Pandas** to collect, clean, and structure property information for **market research, pricing analysis, and tourism/business insights**.

---

<img width="1344" height="768" alt="Airbnb_Web_Scraping" src="https://github.com/satyashubhamjha/Airbnb-website-Web-Scraping-/blob/main/Airbnb%20Scrapping.png" />

---

## 🚀 Project Overview

This project automatically scrapes **Airbnb property listings** and builds a clean, analytics-ready dataset.

### 🔍 From each listing, we capture:
- 📌 **Listing Title**  
- 📍 **Location / City / Neighbourhood**  
- 💸 **Price per Night**  
- 🛏️ **Room Type / Property Type** (Entire home, Private room, etc.)  
- ⭐ **Rating & Number of Reviews**  
- 👥 **Guest Capacity**  
- 🏷️ **Amenities / Highlights (where available)**  
- 🔗 **Listing URL**

### 🔎 **Scraped Scope**
We scrape Airbnb data for multiple locations to ensure a richer dataset that can be used for **city-wise, price-wise, and property-type-wise analysis**.

All scraped data is:
1. Parsed using **BeautifulSoup**  
2. Cleaned & transformed  
3. Stored in a **Pandas DataFrame**  
4. Exported to an **Excel file** for further analysis  

Perfect for students, analysts, and developers showcasing **web scraping + data engineering + Python** skills.

---

## 📂 Project Files

[![Excel](https://img.shields.io/badge/Airbnb_Listings_Dataset-Download-green?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://github.com/satyashubhamjha/Airbnb-website-Web-Scraping-/blob/main/airbnb.csv)

[![Jupyter Notebook](https://img.shields.io/badge/Jupyter_Notebook-View_Analysis-orange?style=for-the-badge&logo=jupyter&logoColor=white)](https://github.com/satyashubhamjha/Airbnb-website-Web-Scraping-/blob/main/Airbnb.ipynb)

---

## 🧰 Tech Stack & Libraries

- 🐍 **Python** – Core language for scraping & data processing  
- 🌐 **Requests** – For sending HTTP requests to Airbnb pages  
- 🥣 **BeautifulSoup (bs4)** – HTML parsing & element extraction  
- 📊 **Pandas** – Creating clean DataFrames & exporting to Excel  
- 🔢 **NumPy** – Data manipulation & helper functions  
- 📓 **Jupyter Notebook** – For EDA & documenting steps  
- 📑 **Excel** – Final export format for analysis  

---

## 🔄 Scraping Workflow

1. **Send Request**  
   - Fetch HTML content for Airbnb search result pages (selected city/region and filters).

2. **Parse HTML with BeautifulSoup**  
   - Extract listing titles, prices, ratings, number of reviews, location, capacity, and links.

3. **Clean & Transform Data**  
   - Remove currency symbols from price  
   - Convert price, rating, and review count to numeric types  
   - Standardize location, room type, and amenity information  

4. **Build Pandas DataFrame**  
   - Combine all scraped listings into a single, well-structured dataset.  

5. **Export to Excel**  
   - Save final dataset as:  
     `airbnb_listings_data.xlsx`

---

## 📊 Possible Analysis & Use Cases

- 📈 **Price comparison** across locations and property types  
- 🏙️ **City-wise demand & supply** patterns  
- ⭐ **Rating distribution** and relationship between price and ratings  
- 🛏️ **Room type analysis** (Entire place vs Private room vs Shared room)  
- 💸 Identify **undervalued or overpriced listings**  
- 📊 Feed data into **Power BI / Tableau / Excel dashboards**  

---

# 🙌 Author  
**SHUBHAM KUMAR JHA**  
📧 Email: **shubhamjha14081@gmail.com**  
🔗 GitHub: **https://github.com/satyashubhamjha**

