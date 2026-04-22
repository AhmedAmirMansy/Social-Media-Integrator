<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge&logo=flask&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Twitter_API-v2-1DA1F2?style=for-the-badge&logo=x&logoColor=white" />
</p>

# 🌐 Social Media Integrator

> A prototype web application that integrates with **Twitter/X** using **OAuth 2.0 with PKCE** — featuring a **Flask backend** for authentication and API requests, and a **Streamlit frontend** for filtering and viewing posts chronologically.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔐 **OAuth 2.0 Authentication** | Secure login using Twitter/X with PKCE integration |
| 📥 **Fetch Recent Tweets** | Retrieves up to 50 recent posts for the authenticated user |
| ⏱️ **Timeline View** | Displays posts ordered chronologically (newest first) |
| 📅 **Date Filtering** | Filter your timeline by selecting a specific date range |
| 👤 **Author Filtering** | Limit displayed posts to specific accounts/authors |
| 🧩 **Separation of Concerns** | Clear architectural boundary between backend API and frontend UI |

---

## 📸 How It Works

The application operates as two separate services:
1. **Backend (Flask):** Handles the secure redirect to Twitter/X, exchanges the authorization code for an access token (PKCE flow), and acts as a proxy for Twitter API calls.
2. **Frontend (Streamlit):** Provides a simple, interactive GUI where the user initiates login, provides the token, and views/filters their tweets.

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.8+**
- A Twitter/X Developer account with a registered App
- Your Twitter App configured for OAuth 2.0 with the Callback URI set to `http://127.0.0.1:5000/callback`

### Installation

1. **Clone the repository and enter the directory:**
   ```bash
   cd social_integrator
   ```

2. **Install the required packages:**
   ```bash
   pip install -r requirements.txt
   ```

### Configuration

Create or modify the `.env` file in the `backend/` directory with your Twitter API credentials:

```env
TWITTER_CLIENT_ID=your_client_id_here
TWITTER_CLIENT_SECRET=your_client_secret_here
TWITTER_REDIRECT_URI=http://127.0.0.1:5000/callback
TWITTER_SCOPE="tweet.read users.read offline.access"
TWITTER_CODE_VERIFIER=a_secure_random_string_for_pkce
TWITTER_CODE_CHALLENGE=the_challenge_derived_from_verifier
TWITTER_CODE_CHALLENGE_METHOD=plain
```

---

## 🖥️ User Guide

### 1. Run the Services

You must run both services in separate terminal windows.

**Backend Terminal:**
```bash
cd backend
python backapp.py
```
*(Runs on `http://127.0.0.1:5000`)*

**Frontend Terminal:**
```bash
cd frontend
streamlit run frontapp.py
```
*(Opens in your browser, usually at `http://localhost:8501`)*

### 2. Login with Twitter/X

On the Streamlit interface, click **"Login with Twitter/X"**. This will open a new tab where you authorize the app. Once authorized, you are redirected back to the Flask backend callback page.

### 3. Paste Access Token

Copy the access token displayed on the callback page. Go back to the Streamlit app, paste it into the provided text area, and click **"Fetch My Tweets"**.

### 4. Filter & View Posts

Use the sidebar or main interface options to:
- Select a **Date Range**
- Select specific **Authors / Accounts**

The matching tweets will be displayed in reverse chronological order below the filters.

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| **Frontend Framework** | Streamlit |
| **Backend Framework** | Flask |
| **API Integration** | Twitter/X API v2, `requests` |
| **Environment Config** | `python-dotenv` |
| **Language** | Python 3 |

---

## 📁 Project Structure

```
social_integrator/
│
├── backend/
│   ├── backapp.py      # Flask application for OAuth and API endpoints
│   └── .env            # Environment variables for Twitter API credentials
│
├── frontend/
│   └── frontapp.py     # Streamlit application for the user interface
│
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

---

<p align="center">
  Built with ❤️ using Python, Flask, and Streamlit
</p>
