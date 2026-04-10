# PPE Violation Detection System

An automated Personal Protective Equipment (PPE) detection web application built with Flask and YOLO. This system monitors images for safety compliance and automatically sends alerts (via Email and Telegram) when violations are detected.

## 🚀 Features

- **Real-Time Detection:** Uses ultralytics YOLO model to detect if individuals are wearing appropriate PPE.
- **Violation Logging:** Identifies specific violations, specifically `no-mask`, `no-hardhat`, and `no-safety-vest`.
- **Automated Alerts:**
  - **Telegram Integration:** Instantly sends localized text-based reports via a Telegram bot.
  - **Email Notifications:** Automatically sends an email attaching the image capturing the exact moment of the violation.
- **Web Interface:** Includes an easy-to-use frontend for submitting images and viewing predictions.

## 🛠️ Technology Stack

- **Backend:** Python, Flask, Flask-CORS
- **Computer Vision:** Ultralytics (YOLO)
- **Frontend:** HTML/CSS/JS (Jinja2 Templates)
- **Integrations:** `smtplib` for Email, Telegram Bot API for alerts via `requests`

## ⚙️ Prerequisites

- Python 3.8+ 
- A trained YOLO model (`best.pt`)
- Telegram Bot Token and Chat ID
- Gmail Account with an App Password (for sending emails)

## 📦 Installation

1. Clone this repository:
   ```bash
   git clone <YOUR_REPOSITORY_URL>
   cd project_aswi
   ```

2. Install the required Python packages:
   ```bash
   pip install flask flask-cors ultralytics requests
   ```

3. Configure your API keys and local paths. Open `app.py` and modify the following configuration variables as needed:
   - `model = YOLO(r"D:\major\code\best.pt")` (Update with your model path)
   - `SENDER_EMAIL` & `APP_PASSWORD` (Your sender email and App Password)
   - `RECEIVER_EMAIL` 
   - `TELEGRAM_BOT_TOKEN` & `TELEGRAM_USER_ID`

## 🏃 Usage

1. Start the Flask application:
   ```bash
   python app.py
   ```

2. Open your web browser and navigate to:
   ```
   http://127.0.0.1:5000/
   ```

3. Upload an image to the interface to trigger the detection processing. 

## 📝 License

This project is open-source. Feel free to modify and customize it for your needs!
