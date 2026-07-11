#  Competitor Price Monitor

A Python-based automated data analytics application engineered to track, monitor, and analyze competitor product pricing in real time. This system helps businesses maintain market competitiveness by isolating price anomalies, detecting pricing strategies, and generating structured market intelligence reports.

---

##  Project Architecture & Components

The repository is organized into distinct modules separating the application layer, the database engine, and the analytical reporting pipelines:

*   **`app.py`:** The primary application entry point containing core data collection logic, scraping schedules, or dashboard views.
*   **`products.db`:** A local SQLite database binary acting as the permanent storage layer for historical competitor prices, product URLs, and tracking rules.
*   **`data/`:** Data directory housing raw incoming price payloads, lookup files, or staging datasets.
*   **`reports/`:** Outbound analytical reporting directory holding exported margin assessments, discount logs, and price change alerts.
*   **`requirement.txt`:** The absolute list of Python packages required to build, test, and run the system.

---

## Getting Started

Follow these operational steps to deploy and execute the competitor price monitoring suite inside your local development environment.

###  Prerequisites
Ensure your local workstation has the following system dependencies installed:
*   **Python 3.8 or newer**
*   **Pip** (Python package installer)
*   An active internet connection (if the engine utilizes live web scrapers or APIs)

### 💻 Installation & Initial Setup

1. **Clone the Repository:**
   ```bash
   git clone 



   cd Competitor_Price_Monitor
   ```

2. **Establish a Virtual Environment (Recommended):**
   ```bash
   # Windows Command Prompt
   python -m venv venv
   .\venv\Scripts\activate

   # macOS / Linux Terminal
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install Required Packages:**
   ```bash
   pip install -r requirement.txt
   ```

4. **Initialize and Run the Application:**
   ```bash
   python app.py
   ```

---

##  Tech Stack & Libraries Used

*   **Core Logic:** `Python 3.x` for scheduling, tracking algorithms, and logic execution.
*   **Data Storage:** `SQLite (products.db)` for fast, serverless relational data queries.
*   **Reporting Output:** Custom Python pipelines exporting metrics straight to the `reports/` workspace.

---

##  License
This project is open-source and free to modify for educational or portfolio display purposes.
