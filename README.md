# 🛡️ NetShield

**NetShield** is a Flask-based web application built using Python, HTML, CSS, and JavaScript. It uses SQLite for database management and provides a foundation for a web-based application.

## 🚀 Technologies Used

- **Python** – Backend programming
- **Flask** – Web framework
- **HTML5** – Webpage structure
- **CSS3** – Styling and layout
- **JavaScript** – Frontend interactivity
- **SQLite** – Database management
- **Gunicorn** – Production WSGI server
- **Git & GitHub** – Version control and project hosting
- **Render** – Cloud deployment

## 📁 Project Structure

```text
NetShield/
│
├── app.py
├── database.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── static/
│   ├── style.css
│   └── app.js
│
├── templates/
│   └── index.html
│
└── tests/
    └── test_netshield.py
```

## ⚙️ Installation and Setup

Follow these steps to run NetShield on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/Akashdubey2008/Net-shield.git
```

### 2. Navigate to the Project Folder

```bash
cd Net-shield
```

### 3. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
python app.py
```

### 6. Open in Browser

Visit:

```text
http://127.0.0.1:5000
```

## 🌐 Live Deployment

NetShield is deployed using **Render**.

- **Hosting Platform:** Render
- **Deployment Branch:** `main`
- **Build Command:**

```bash
pip install -r requirements.txt
```

- **Start Command:**

```bash
gunicorn app:app
```

## 🗄️ Database

NetShield uses SQLite for database management.

- Database operations are handled through `database.py`.
- SQLite provides lightweight local database storage.

**Note:** On hosting platforms with temporary filesystems, local SQLite data may not persist across restarts or redeployments.

## 👨‍💻 Developer

**Akash Dubey**

- GitHub: [Akashdubey2008](https://github.com/Akashdubey2008)
- Project Repository: [NetShield](https://github.com/Akashdubey2008/Net-shield)
- Deploy link:   ( https://net-shield-3.onrender.com )

## 📄 License

This project is created for
