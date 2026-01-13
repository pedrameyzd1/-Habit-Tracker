# 📌 Habit Tracker App – Development Roadmap

A simple yet powerful Habit Tracker application designed to help users build and maintain good habits through consistency, streaks, and progress tracking.

This document outlines the **full development roadmap**, from planning to deployment.

---

## 🎯 Project Goals

- Help users track daily and weekly habits
- Encourage consistency using streaks
- Provide clear visual progress
- Build a clean, scalable, real-world application

---

## 🧠 Core Features (MVP)

- Create, edit, and delete habits
- Daily / weekly habit frequency
- Mark habits as completed
- Automatic streak calculation
- Local data persistence
- Minimal and clean UI

---

## 🛠️ Tech Stack Options

### Option A – Mobile App (Recommended)
- **Frontend:** Flutter (Dart)
- **State Management:** Riverpod / Provider
- **Local Storage:** Hive or SQLite
- **Backend (Optional):** Firebase
  - Firestore
  - Firebase Authentication

### Option B – Web App
- **Frontend:** React.js
- **Styling:** Tailwind CSS
- **Backend:** Node.js + Express
- **Database:** MongoDB
- **Authentication:** JWT

### Option C – Python-Based Web App
- **Backend:** Flask or Django
- **Database:** SQLite
- **Frontend:** HTML + CSS + JavaScript

---

## 🗂️ Database Design

### Habit
```text
id
title
frequency (daily / weekly)
created_at
