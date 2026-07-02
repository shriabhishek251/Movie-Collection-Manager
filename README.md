# 🎬 Movie Collection Manager

A Flask-based web application that lets users build and manage a personal movie collection. Search for movies using The Movie Database (TMDb) API, add them to your collection, rate them, write reviews, and automatically rank them based on ratings.

---

## ✨ Features

- 🔍 Search movies using the TMDb API
- ➕ Add movies to your personal collection
- ⭐ Give ratings out of 10
- ✍️ Write personal reviews
- 🏆 Automatic ranking based on movie ratings
- 🗑️ Delete movies from the collection
- ✏️ Update ratings and reviews
- 💾 Store movie data using SQLite
- 🎨 Responsive user interface built with Bootstrap

---

## 🛠️ Tech Stack

- Python
- Flask
- Flask-SQLAlchemy
- Flask-WTF
- Bootstrap
- SQLite
- SQLAlchemy
- Requests
- TMDb API

---

## 📂 Project Structure

```
Movie-Collection-Manager/
│
├── main.py
├── requirements.txt
├── instance/
│   └── movies.db
├── static/
│   └── css/
├── templates/
│   ├── index.html
│   ├── add.html
│   ├── edit.html
│   ├── select.html
│   └── base.html
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/shriabhishek251/movie-collection-manager.git
```

### 2. Navigate into the project

```bash
cd movie-collection-manager
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Configure TMDb API

Create a free account on **The Movie Database (TMDb)** and generate an API key.

Replace:

```python
MOVIE_DB_API_KEY = "USE_YOUR_OWN_CODE"
```

with your own API key in `main.py`.

---

## ▶️ Run the Application

```bash
python main.py
```

Then open:

```
http://127.0.0.1:5000
```

---

## 📸 Features in Action

- Search for a movie
- Select the desired result
- Add it to your collection
- Rate it
- Write a review
- View automatically updated rankings
- Edit or delete movies anytime

---

## 📚 What I Learned

Through this project, I learned:

- Building web applications with Flask
- Working with REST APIs
- Making HTTP requests using Requests
- Database management with SQLAlchemy
- Using Flask-WTF for form handling
- CRUD operations (Create, Read, Update, Delete)
- Jinja templating
- Integrating Bootstrap into Flask projects

---

## Author
Abhishek Kumar
