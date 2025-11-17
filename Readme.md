# 🏫 School FeedBack And Instuctions Management System

A full-stack web application built with **Django (Backend)** and **React (Frontend)**.  
It provides role-based features for **Students**, **Teachers**, and the **Headmaster**, including instructions, feedback, search, and complete user management.

---

# 🌐 Live Demo

### 🟢 **(Live Website)**  
👉 https://school-eight-pi.vercel.app/

---

## 🚀 Tech Stack

### **Frontend**
- React (Vite)
- Tailwind CSS
- Axios
- React Router

### **Backend**
- Django
- Django REST Framework
- JWT Authentication (SimpleJWT)

### **Deployment**
- Frontend → **Vercel**
- Backend → **Render**

---

# 🎯 Features

## 🔐 Authentication & Authorization
- JWT-based login & registration  
- Access + Refresh tokens  
- Role-based component visibility  
- Protected routes  

---

## 🧑‍🎓 Student Features
- Submit feedback to teachers/headmaster  
- View instructions posted for them  

---

## 👩‍🏫 Teacher Features
- Post instructions for students  
- View student feedback only  
- Cannot edit or delete feedback  

---

## 🧑‍🏫 Headmaster Features (Full Access)
- Add/Edit/Delete **all instructions**  
- Add/Edit/Delete **all feedback**  
- View everything  
- Manage all user accounts  

---

## 👥 User Management Module (Headmaster Only)
- List all users  
- Edit:
  - Username  
  - Email  
  - Password  
  - Role  
- Delete users  
- Search users  
- Full admin-style control  

---

## 🔍 Search Functionality
Search is implemented in:
- Instructions  
- Feedback  
- Users (Headmaster module)  

---

# 📦 Local Installation Guide

## 🖥️ Backend (Django)

```bash
git clone https://github.com/Yash7776/School
cd School/School
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
