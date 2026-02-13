# 🐾 PetCare Application

PetCare is a full-stack veterinary management application enabling pet owners to register pets, book vet appointments, track medical history, and browse products. An Admin role manages vets, appointments, and system operations.

---

## 🚀 Tech Stack

**Frontend**
- React + Vite
- TypeScript
- Axios
- Lucide Icons

**Backend**
- Spring Boot
- Spring Security (JWT + BCrypt)
- MySQL
- Maven
- Java Mail (Email Service)
- Razorpay Payment Integration

---

## 📁 Project Structure

```
petcare_application/
 ├── Frontend/
 └── Backend/
```

---

## ▶️ Backend Setup

### **1. Requirements**
- Java 17+
- Maven
- MySQL 8+

### **2. Create DB**
```sql
CREATE DATABASE petcare_db;
```

### **3. Configure DB**
Edit:
```
Backend/src/main/resources/application.properties
```

Set your DB credentials:
```
spring.datasource.url=jdbc:mysql://localhost:3306/petcare
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```

---

## 🔐 Admin Setup (Hash Generated in Main Class)

Admin hash is automatically generated in the **main application class** on startup.

The password used for hashing is:
```
admin123
```

Console output example:
```
Generated Admin Password Hash: $2a$10$Q3YsHj2j...
```

Insert into DB:

```sql
INSERT INTO users (email, password_hash, role, created_at)
VALUES (
  'admin@gmail.com',
  'PASTE_HASH_HERE',
  'ADMIN',
  NOW()
);
```

Then login as:
```
email    : admin@gmail.com
password : admin123
```

---

## 📧 Email Service Integration

The backend includes email functionality (e.g., OTP, notifications).

Edit email credentials in:
```
Backend/src/main/resources/application.properties
```

Replace placeholders:
```
spring.mail.username=YOUR_EMAIL
spring.mail.password=YOUR_EMAIL_APP_PASSWORD
```

Use an App Password (Gmail recommended).

---

## 💳 Razorpay Integration (Backend)

Razorpay is integrated for handling payments.

Replace keys in:
```
Backend/src/main/resources/application.properties
```

Example:
```
razorpay.key_id=YOUR_RAZORPAY_KEY
razorpay.key_secret=YOUR_RAZORPAY_SECRET
```

---

## ▶️ Frontend Setup

```sh
cd Frontend
npm install
npm run dev
```

Runs at:
```
http://localhost:5173
```

---

## 🔐 Frontend `.env` Setup (Mandatory)

Create:
```
Frontend/.env
```

Add:

```
VITE_BACKEND_URL=http://localhost:8080
VITE_RAZORPAY_KEY=YOUR_RAZORPAY_KEY
```

Restart frontend after editing `.env`.

---

## 🧩 Features

✔ User Registration & Login  
✔ JWT Auth  
✔ Admin Panel  
✔ Appointment Scheduling  
✔ Vet Approval System  
✔ Email Notifications  
✔ Razorpay Payments  
✔ Pet Profiles & Medical Notes  
✔ Password Hashing (BCrypt)  
✔ MySQL DB Storage  

---

## 📦 Database Overview

| Table          | Purpose |
|----------------|---------|
| `users`        | admins, vets, and pet owners |
| `pets`         | pet details |
| `appointments` | vet bookings |
| `medical_notes`| vet notes |
| `store_items`  | shop products |
| `orders`       | purchase orders |

---

## 📡 API Overview (Brief)

**Auth**
```
POST /auth/login
POST /auth/register
```

**Admin**
```
PATCH /admin/vets/{id}/approve
PATCH /admin/vets/{id}/reject
```

**Payments**
```
POST /payments/create-order
```

---

## 🛠 Future Enhancements

- Deploy backend & DB (Render / Railway / AWS / EC2)
- Deploy frontend (Netlify / Vercel)
- Dockerization
- Swagger UI Docs
- Push Notifications
- Cloud file upload (S3 / Cloudinary)

---

## 👨‍💻 Developer

**Backend : Sai Sriram Magapu**
**Frontend : Malladi Siva RamaKrishna**

---
