# SmartFloodAI: LSTM-Based Flood Forecasting & Alert System

SmartFlood AI combines river gauge data with an LSTM forecast to estimate water levels three hours ahead. A web dashboard shows observations and forecast trends, and a LINE chatbot delivers alerts.

**My contribution.** I built the web dashboard, backend, and LINE chatbot, and integrated the LSTM model developed by a teammate. Our team won first place in the high school division of the 20th SCB Challenge.

The project was built to help communities prepare for flooding using public river-level observations, forecasts, and LINE alerts.

---

## Usage example

[Open the water-level forecast dashboard](https://ai-water.tesaban6.ac.th/). Compare recent gauge readings with the three-hour forecast curve to see how the system presents predicted changes in water level.

## 🏛️ System Architecture

The system separates Python ingestion and forecasting on Google Cloud from the PHP API and MySQL database deployed on an AppServ host.

<p align="center">
    <img src="./images/Structure_AI_model.png" width="700" alt="SmartFloodAI Architecture Diagram">
</p>

1. **Data ingestion (GCP):** Google Cloud Scheduler triggers the Python Cloud Function every 15 minutes.
2. **Processing (Python):** Fetch and clean river observations from government APIs.
3. **API request:** Send the processed observations to the PHP endpoint over an HTTP tunnel.
4. **Storage (AppServ):** The PHP endpoint validates incoming data and stores it in MySQL.
5. **Forecasting (GCP):** A scheduled Python job reads observations through the API and runs the LSTM model for a three-hour forecast.
6. **Forecast storage:** Send the forecast values back through the PHP API for storage in MySQL.
7. **Dashboard (React):** Read observations and forecasts through the PHP API and display them as charts.
8. **Alerts:** Compare forecasts with configured thresholds and send notifications through the LINE Messaging API.

---

## ✨ Key Features

* **LSTM forecasting:** Forecasts river water levels three hours ahead.
* **Dashboard:** React and Tailwind display current measurements and forecast trends.
* **Hybrid deployment:** Cloud services run the model while the on-premises host stores the data.
* **Service connectivity:** An HTTP tunnel and reverse proxy connect the services without opening the AppServ port directly.
* **Scheduling:** Google Cloud Scheduler runs the recurring jobs.

---

## 🛠️ Technology Stack

* **AI and data processing (GCP):** Python, TensorFlow/Keras, pandas, and scikit-learn.
* **Backend (API/Database - AppServ):** **PHP**, **MySQL**, AppServ
* **Frontend:** **React**, Tailwind CSS
* **DevOps & Services:** Google Cloud Scheduler, Google Cloud Functions, Line Messaging API, Secure HTTP Tunneling
* **Core Libraries:** `requests` (Python), `numpy` (Python)

---

## ⚙️ Setup & Installation

The project has three parts: the Python ingestion and prediction jobs, the PHP/MySQL API, and the React dashboard.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/KitzSonx/SmartFloodAI-Predictive-Water-Alert-System.git
    cd SmartFloodAI-Predictive-Water-Alert-System
    ```

### 2. Backend Setup (Python - GCP)

The following directory contains the ingestion code for Google Cloud Functions.

```bash
cd backend/01_data_ingestion_gcp
pip install -r requirements.txt
```
* **Environment variables:** Configure the values in your local environment or in the deployed cloud function:
    ```ini
    # Example Python environment

    # PHP API endpoint served by AppServ
    PHP_ENDPOINT_URL=https://your-secure-tunnel-address/insert_water_data.php

    # API key shared by the Python client and PHP endpoint
    PHP_API_KEY=YOUR_SECRET_KEY_FOR_PHP

    # Optional LINE bot token
    LINE_CHANNEL_ACCESS_TOKEN=yyy
    ```

### 3. Backend Setup (PHP - AppServ)

The PHP API connects to MySQL on the AppServ host.

1. Deploy the files in `backend/backend_php_api/` to your AppServ host.
2. **Database:** Import `backend/database/schema.sql` into MySQL.
3. **Configuration:** Create `config.php` from `config.example.php` and set the connection details.
    *Example PHP configuration:*
    ```php
    <?php
    // config.example.php
    define('MYSQL_HOST', 'localhost');
    define('MYSQL_USER', 'your_database_username');
    define('MYSQL_PASSWORD', 'YOUR_SECRET_PASSWORD_HERE');
    define('MYSQL_DB', 'flood_db');
    
    // Use the same API key as the Python service.
    define('EXPECTED_API_KEY', 'YOUR_SECRET_KEY_FOR_PHP');
    
    $conn = mysqli_connect(MYSQL_HOST, MYSQL_USER, MYSQL_PASSWORD, MYSQL_DB);
    ?>
    ```
    *Keep the configured `config.php` outside version control.*

### 4. Frontend Setup (React)

```bash
cd frontend
npm install
npm start
```
* Configure the dashboard's API URL to point to `get_chart_data.php` on your AppServ host.

---

## 🚀 Future Improvements

* [ ] Evaluate additional inputs such as weather and precipitation.
* [ ] Explore a conversational interface for questions about water conditions.
* [ ] Evaluate alternative forecast models, including stacked and bidirectional LSTMs.

---

## 📄 License

This project is licensed under the MIT License.
