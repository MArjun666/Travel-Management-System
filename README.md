# 🌍 Travel Management System

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=java)
![JSP & Servlet](https://img.shields.io/badge/JSP%20%26%20Servlet-MVC-blue?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-DB-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![Frontend](https://img.shields.io/badge/UI-Glassmorphism-purple?style=for-the-badge)

## 📖 About The Project

The **Travel Management System** is a full-stack web application designed to simulate a premium travel booking experience. Built using the **Java Enterprise (J2EE)** stack, it follows the **MVC architecture** to provide a robust backend with a modern, responsive frontend.

Unlike standard booking forms, this system implements a real-world **Digital Wallet Logic**. Users must top up their virtual wallet to book services. The backend handles complex SQL transactions to ensure funds are deducted securely and bookings are confirmed only when successful.

## ✨ Key Features

### 🖥️ User Experience (UI/UX)
*   **Glassmorphism Design:** A modern UI using semi-transparent glass cards, CSS grids, and a premium Gold/Dark Blue color palette.
*   **Responsive Layout:** Fully unified design across Home, Booking, Contact, and Profile pages.
*   **Dynamic Dashboard:** Real-time updates of wallet balance and booking status in the navigation bar.

### 💼 Core Functionalities
*   **Secure Authentication:** User Login & Registration protected with **BCrypt Password Hashing**.
*   **Digital Wallet System:** Users can add funds to their wallet. System checks for sufficient balance before processing any booking.
*   **Profile Management:** Users can update their details and upload/change **Profile Pictures** (File I/O).
*   **Service Modules:** Distinct catalog pages for:
    *   ✈️ **Flights** (Departure Board style)
    *   🏨 **Luxury Hotels** (Star ratings & pricing)
    *   🤿 **Sea Adventures** (Activities booking)
    *   🍲 **Exotic Dining** (Menu selection)
*   **Booking History:** A detailed table view of all past and upcoming trips.

### ⚙️ Technical Highlights
*   **Transaction Management:** Uses SQL `COMMIT` and `ROLLBACK` to ensure booking data consistency.
*   **MVC Architecture:** Separation of concerns using Models (POJOs), Views (JSPs), and Controllers (Servlets).
*   **JDBC:** Direct and efficient database connectivity.

---

## 🛠️ Tech Stack

*   **Languages:** Java (JDK 17), SQL, HTML5, CSS3, JavaScript.
*   **Backend:** Java Servlets, JSP (JavaServer Pages), JDBC.
*   **Database:** MySQL Server 8.0.
*   **Server:** Apache Tomcat 9.0.
*   **Build Tool:** Maven.
*   **IDE:** Eclipse Enterprise Edition.

---

## 📸 Screenshots

<!-- Tip: Upload your screenshots to a folder named 'screenshots' in your repo and uncomment below -->

| Home Page |
|:---:|
|<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5f8f104e-0c82-4fb7-b367-6816d8c5edb9" />
| Booking & Wallet |
|<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/24dd9597-66b5-407d-95e5-7c7a714c94d0" />

| Services Catalog |
|:---:|
| <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a8aaf38a-ed6a-4b02-9ab4-165f5d7768be" /> |
| User Profile |
| <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1aa63dc1-2302-4ef2-b16f-e341d001010f" /> |

---

## 🚀 Setup & Installation

### 1. Database Configuration
Open **MySQL Workbench** and execute the following SQL to set up the schema:

```sql
CREATE DATABASE sangam;
USE sangam;

-- User Table with Wallet & Profile Pic support
CREATE TABLE travel (
    tid INT AUTO_INCREMENT PRIMARY KEY,
    tfullname VARCHAR(100),
    temail VARCHAR(100) UNIQUE,
    tusername VARCHAR(50) UNIQUE,
    tpassword VARCHAR(255),
    profile_picture_filename VARCHAR(255),
    wallet_balance DOUBLE DEFAULT 0.0
);

-- Bookings Table with Cost & Type support
CREATE TABLE bookings (
    bid INT AUTO_INCREMENT PRIMARY KEY,
    user_tid INT,
    fullname VARCHAR(100),
    email VARCHAR(100),
    phone VARCHAR(20),
    destination VARCHAR(100),
    travel_date DATE,
    message TEXT,
    booking_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    booking_type VARCHAR(50),
    total_cost DOUBLE DEFAULT 0.0,
    FOREIGN KEY (user_tid) REFERENCES travel(tid) ON DELETE CASCADE
);

-- Exploring Packages
CREATE TABLE packages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    duration VARCHAR(50),
    features TEXT,
    price DOUBLE NOT NULL,
    image_url VARCHAR(255)
);
```

---
### 2. Import into Eclipse
    Clone this repository: git clone https://github.com/YourUsername/Travel-Management-System.git

    Open Eclipse IDE.

    File > Import > Maven > Existing Maven Projects.

    Select the cloned folder.

---
### 3. Configure Database Credentials

  Go to src/main/java/com/dao/TravelDao.java and update the constants:

  *  **private static final String DB_URL = "jdbc:mysql://localhost:3306/sangam";**
  *  **private static final String USER = "root"; // Your MySQL Username**
  *  **private static final String PASS = "your_password"; // Your MySQL Password**

---

### 4. private static final String DB_URL = "jdbc:mysql://localhost:3306/sangam";
* **private static final String USER = "root"; // Your MySQL Username**
* **private static final String PASS = "your_password"; // Your MySQL Password**

---
## 📂 Project Structure
```TravelWebApp
│
├── src/main/java/com
│   ├── controller   # Servlets (Login, Register, Booking, Wallet, Profile)
│   ├── dao          # Database Access Objects (CRUD + Transactions)
│   └── model        # Java Classes (User, Booking)
│
├── src/main/webapp
│   ├── css          # Global styles (style.css - Glassmorphism logic)
│   ├── images       # Hero images and icons
│   ├── profile_pics # Folder for uploaded user avatars
│   ├── WEB-INF      # Web config and Libraries
│   └── *.jsp        # Views (index, booking, wallet, etc.)
│
└── pom.xml          # Maven dependencies (MySQL Connector, JSTL, BCrypt)```
