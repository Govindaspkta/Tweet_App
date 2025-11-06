# 🐦 Django TweetApp

A simple tweet posting web app built using **Django** and **Bootstrap**.

## 🚀 Features
- Post, edit, and delete tweets
- Bootstrap UI for styling
- Django ORM and forms
- User authentication and registration
- Search tweets by username or content

## 🛠️ Tech Stack
- **Backend:** Django (Python)
- **Frontend:** HTML, CSS, Bootstrap
- **Database:** SQLite (default)

## 💻 Setup

```bash
# Clone the repository
git clone https://github.com/Govindaspkta/Tweet_App.git
cd Tweet_App/tweetProject

# Create virtual environment
python -m venv venv
venv\Scripts\activate  # on Windows

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Start server
python manage.py runserver
