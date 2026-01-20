# Election Website 🗳️

A full-stack web application that simulates an election system. This repository represents the **real development version** of the project, where all progress is committed step by step so others can follow along.

---

## 📌 Table of Contents

* [Project Description](#project-description)
* [Features](#features)
* [Tech Stack](#tech-stack)
* [Project Structure](#project-structure)
* [Installation](#installation)
* [Usage](#usage)
* [Important Notes](#important-notes)
* [Roadmap](#roadmap)
* [Contributing](#contributing)
* [Support](#support)
* [Author](#author)
* [License](#license)

---

## 📖 Project Description

This project is built as part of a learning and development journey to create a realistic election system using modern web technologies. The application allows users to view elections, see candidates, cast votes, and view results.

The goal is to build everything from scratch while keeping the codebase clean, documented, and easy to follow.

---

## ✨ Features

* View candidates
* View parties
* View election results
* VoteGuide to help with choosing a political party
* User-friendly interface
* Modular frontend and backend
* RESTful backend API

(Features will expand over time.)

---

## 🧰 Tech Stack

### Frontend

* Vue.js (Vite)
* HTML
* CSS
* JavaScript

### Backend

* Java
* Spring Boot

### Database
* In memory (h2)
* Real online database to be added

---

## 📁 Project Structure

```
elections-website/
├── election-frontend/   # Vue frontend
├── election-backend/    # Spring Boot backend
└── README.md
```

---

## 🚀 Installation

### Requirements

Make sure you have the following installed:

* Node.js
* npm
* Java JDK 17+
* IntelliJ IDEA (recommended)

---

Clone the repository

If you want a clean starter version of this project, clone the template repository:
```bash
git clone https://github.com/shakhianwari/election-website-template.git
cd election-website-template
```

### Frontend Setup

```bash
cd election-frontend
npm install
npm run dev
```

---

### Backend Setup

1. Open `election-backend` in IntelliJ
2. Let Maven/Gradle sync
3. Run the Spring Boot application

---

## ▶️ Usage

Once both frontend and backend are running:

* Open the frontend in your browser
* View available elections
* Select candidates
* Cast votes
* View results

---

## ⚠️ Important Notes

### Large XML Datasets

You are **NOT allowed** to push the XML files containing real election data to this repository.

Reason:

* Each election dataset is ~2GB
* GitHub does not support such large files

Recommended alternatives:

* Use a small sample dataset
* Store real datasets locally
* Use cloud storage

---

## 🗺️ Roadmap

Planned improvements:

* Database integration
* Authentication system
* Admin panel
* Result analytics
* Deployment
* Unit testing

---

## 🤝 Contributing

This is a personal learning project, but others are welcome to explore and experiment with it.

You are free to:

* Fork this repository

* Pull it to your own computer

* Push it to your own GitHub repo

Modify it for learning purposes
---

## 🆘 Support

If you have questions or suggestions, open an issue on GitHub.

---

## 👤 Author

**Sakhi Anwari**
Software Engineering Student

---

## 📄 License

This project is for educational purposes only.

---

If you find this project useful, consider starring the repository!
