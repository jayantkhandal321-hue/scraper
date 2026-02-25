# 🕸️ Event Scraper — District.in  

A simple **Python + Selenium**-based scraper that automatically collects **event listings** from [district.in](https://www.district.in) for any city, and saves them into an Excel file (`events.xlsx`).  

---

## 🚀 Features
- Scrapes events from multiple categories (music, nightlife, comedy, sports, etc.)  
- Generates unique IDs for each event using MD5 hash  
- Updates existing entries and marks expired ones  
- Stores data in a clean Excel sheet  
- Can run continuously with auto-updates  

---

## 🧩 Project Structure
```
├── main.py        # Main runner that handles the scrape loop
├── scraper.py     # Fetches and parses event data from District.in
├── storage.py     # Saves and updates Excel data
└── README.md      # Project documentation
```

---

## 🛠️ Requirements

| Dependency | Version |
|-------------|----------|
| Python | 3.8+ |
| Google Chrome | Latest |
| ChromeDriver | Match your Chrome version |
| Selenium | 4.x |
| openpyxl | 3.x |

### Install dependencies:
```bash
pip install selenium openpyxl
```

---

## ⚙️ Setup & Usage

1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/event-scraper.git
   cd event-scraper
   ```

2. **(Optional) Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate   # macOS / Linux
   venv\Scripts\activate      # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the scraper**
   ```bash
   python main.py --city Jaipur
   ```

---

## 📂 Output
The script generates or updates an Excel file named **`events.xlsx`** with columns:

| id | event_name | date | venue | city | category | url | status | last_seen |
|----|-------------|------|--------|------|-----------|------|----------|------------|

Old events are automatically marked as **Expired**.

---

## 🧠 Key Concepts

- **Headless Chrome** via Selenium  
- **Data deduplication** using MD5 hash  
- **Excel storage** with automatic update logic  
- **Continuous scraping loop** with configurable delay  

---

## 🪲 Troubleshooting

- **ChromeDriver not found:**  
  Add `chromedriver` to your PATH or update the path in `scraper.py`.

- **Elements not found:**  
  Page structure on District.in may have changed — inspect elements and adjust selectors.

- **Excel file errors:**  
  Close `events.xlsx` before running the script to avoid file lock issues.

---

## 🧱 Future Improvements
- Add logging instead of print statements  
- Replace `time.sleep(5)` with `WebDriverWait`  
- Support saving to CSV or database  
- Add Dockerfile for easy deployment  

---

## 📜 License
MIT License © 2026 — Open for learning and personal use.

---

### 🌟 Support
If this project helped you, don’t forget to ⭐ **star the repository** on GitHub!
