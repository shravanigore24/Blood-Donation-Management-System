# 🩸 Online Blood Donation Management System

## 📌 Project Overview

The Online Blood Donation Management System (OBDMS) is a request-based platform that connects blood donors with people and hospitals in need of blood. It ensures genuine blood donation requests, medical compatibility matching, and donor privacy.

It follows a donor-first, request-based architecture where:

- Donors cannot donate without a valid blood request.
- Matching is based on medical blood compatibility.
- Contact details are shared only after request acceptance.
- No fake blood stock or inventory logic is maintained.

## ✨ Key Features

- Request-based blood donation system
- Medical blood compatibility matching
- Secure donor privacy
- Role-based access (Donor / Hospital / Requester)
- Email notifications using SMTP integration
- Donation history tracking
- No fake blood inventory or stock logic

## 📦 Core Modules

1. Donor Module
2. Hospital Module
3. Blood Request Module
4. Matching & Notification Module
5. Donation Tracking Module
6. Admin Module (Future Enhancement)

## 🔄 System Flow

1. User or hospital creates a blood request.
2. System matches compatible donors by blood group and city.
3. Donors receive email notifications.
4. Donor accepts or rejects the request.
5. Contact details are shared after acceptance.
6. Physical blood donation takes place.
7. Request is marked as fulfilled.

## 🛠️ Technology Stack

### Frontend
- HTML
- CSS
- Bootstrap

### Backend
- Python
- Django Framework

### Database
- SQLite3

### Email & Notifications
- Gmail SMTP
- In-app notification system

## 🗄️ Database Models Used

- User (Django built-in)
- Donor
- Hospital
- BloodRequest
- RequestMatch
- DonorDonation
- DonorNotification

## 🔐 Security & Validation

- Role-based authentication
- Donor cannot donate without an accepted request
- Request cannot be modified after fulfillment or cancellation
- Self-donation prevention
- Aadhaar stored as last four digits only
- Full model-level validation using `clean()`

## ⚙️ Installation Guide

### 1. Clone Repository

```bash
git clone https://github.com/shravanigore24/Blood-Donation-Management-System.git
cd Blood-Donation-Management-System
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Requirements

```bash
pip install -r requirements.txt
```

### 4. Run Migrations

```bash
python manage.py migrate
```

### 5. Run Development Server

```bash
python manage.py runserver
```

Open the following address in your browser:

`http://127.0.0.1:8000/`

## 📄 Requirements

- Python
- Django >= 5.0
- SQLite3

## 🔮 Future Enhancements

- SMS alerts for emergencies
- Distance-based donor matching
- AI-based blood demand prediction
- Analytics dashboard for hospitals
- Mobile application integration
- Admin monitoring module

## 📚 References

- Django Official Documentation
- Python Official Documentation

## 🔗 GitHub Repository

[Online Blood Donation Management System](https://github.com/shravanigore24/Blood-Donation-Management-System)

## 👩‍💻 Author

**Shravani Gore**

GitHub Profile: [@shravanigore24](https://github.com/shravanigore24)
