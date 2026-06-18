# 🏘️ NeighbourWatch — Neighbourhood Issue Reporter

A full-stack community app built with **Python + Streamlit** featuring login/signup and a neighbourhood issue reporting system. All data is stored in CSV files.

---

## ✨ Features

### 🔐 Authentication
- Sign Up with Full Name, Username, Email, Password
- Login with username + password (SHA-256 hashed)
- All accounts saved to `users.csv`
- All login attempts logged to `login_log.csv`

### 📋 Issue Reporter
- **8 Issue Categories:** Road & Potholes, Garbage & Waste, Street Lights, Water & Drainage, Noise Complaints, Parks & Public Spaces, Abandoned Property, Safety Hazard
- **Report Details:** Title, Description, Location, Urgency (Low/Medium/High), Photo Upload
- Each report gets a unique ID (RPT-0001, RPT-0002 ...)
- All reports saved to `reports.csv`

### 📁 My Reports
- View all your personal submitted reports
- Stats: total, open, high urgency, categories used

### 🌍 Community Board
- See all reports from all users
- Filter by Category, Urgency
- Sort by Newest, Oldest, or Urgency

### 📊 Dashboard
- Community-wide stats and charts
- Issues by category (bar chart)
- Issues by urgency (bar chart)
- Recent activity table

---

## 📁 Project Structure

```
neighbourwatch/
├── app.py              # Main Streamlit app
├── requirements.txt    # Python dependencies
├── README.md
├── users.csv           # Auto-created on first signup
├── login_log.csv       # Auto-created on first login
├── reports.csv         # Auto-created on first report
└── report_photos/      # Auto-created folder for uploaded photos
```

---

## 🚀 Run Locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

Open `http://localhost:8501`

---

## ☁️ Deploy on Streamlit Cloud

1. Push this repo to GitHub
2. Go to share.streamlit.io → New app
3. Select repo, branch `main`, file `app.py`
4. Click Deploy

---

## 📊 CSV Schema

### users.csv
| username | email | password_hash | full_name | created_at |

### login_log.csv
| username | timestamp | status |

### reports.csv
| report_id | username | full_name | category | title | description | location | urgency | status | photo_path | submitted_at |
