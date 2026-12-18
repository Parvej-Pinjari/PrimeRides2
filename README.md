---

## 🧭 Home Section
<img src="SNAPSHOTS/home.png" width="90%">

## 🛠 Admin Dashboard
<img src="SNAPSHOTS/admin.png" width="90%">

## 👤 User Panel
<img src="SNAPSHOTS/user.png" width="90%">

## 🚖 Driver Panel
<img src="SNAPSHOTS/Driver.png" width="90%">

---

<h1 align="center">🚗 PrimeRides – Online Car Rental System</h1>

<p align="center">
  A modern web-based car rental application to book premium rides easily & securely – now with a complete <b>Driver Management System</b>.
</p>

<p align="center">
  <a href="https://primerides.vercel.app" target="_blank">🌍 Live Demo</a> •
  <a href="https://github.com/Parvej-Developers" target="_blank">💻 GitHub</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML-5-orange"/>
  <img src="https://img.shields.io/badge/CSS-3-blue"/>
  <img src="https://img.shields.io/badge/JavaScript-ES6-yellow"/>
  <img src="https://img.shields.io/badge/Backend-Supabase-green"/>
  <img src="https://img.shields.io/badge/Database-PostgreSQL-blue"/>
  <img src="https://img.shields.io/badge/Deployment-Vercel-black"/>
</p>

## 📌 Abstract

The system enables users to register, browse available vehicles, filter cars based on preferences, and book rentals for specific dates and durations – **with or without a driver**. It features secure user authentication, real-time car availability, booking history, and automated rental cost calculation.

The platform now has **three role-based panels – Admin, User and Driver**. Users can apply to become a driver by submitting their documents, admins verify and approve the request, and approved drivers can accept ride requests, run trips and track their earnings.

Authentication and database management are handled using **Supabase (PostgreSQL)**, ensuring secure login, role-based access control, database triggers for data consistency, and reliable storage of user, vehicle, driver and booking data.

---

## 🆕 What's New in This Version

- 🚖 **New Driver Panel** (third panel alongside Admin & User)
- 📝 **Driver Request system** – users can apply to become a driver, with live application tracking
- 📂 **Document management** – profile documents are uploaded and stored securely in the database
- ✅ **Admin driver verification** – full user details + document viewer modal before approval
- ⚙️ **PostgreSQL Trigger** to keep user and driver request status in sync automatically
- 🔁 **Switch to Driver Panel** button, visible only to approved drivers
- 🚘 **Booking with Driver** – users can book a car along with a driver
- 🎯 **Manual driver assignment** by admin through a pop-up card layout
- 🟢 **Driver Active / Inactive** availability toggle
- 📍 **Professional booking tracking UI** for users
- 💰 **Driver earnings & earnings history**, and a **My Rides** history page
- 🎨 **UI overhaul** of Admin, User and Driver panels with a consistent colour theme

---

## 🎯 Project Overview

### 🔹 Introduction

The Car Rental Application is a web-based platform designed to simplify and digitalize the process of renting cars. Users can browse, check details, and book vehicles online (self-drive or with a driver) without visiting a rental office.

### 🔹 Purpose of the System

- Replace manual rental processes
- Reduce errors and paperwork
- Ensure secure data handling and document verification
- Provide a faster and more reliable rental experience
- Allow verified drivers to earn through the platform

---

## 👤 User Roles

### 🔑 Admin Role

The administrator manages the entire system by:

- Adding new cars
- Updating vehicle details
- Managing availability
- Viewing and controlling bookings
- Reviewing driver requests, verifying documents and approving / rejecting drivers
- Manually assigning verified, active drivers to bookings

This centralized control ensures accuracy and prevents booking conflicts.

### 👥 User Role

Users can:

- Create an account
- Login securely
- Upload & update profile documents
- Browse available cars
- View specifications & prices
- Book vehicles for selected time periods (with or without a driver)
- Track their bookings and view assigned driver details
- Download invoices
- Apply to become a driver and track the application status

The interface is designed to be **simple, clean, and responsive**.

### 🚖 Driver Role

Approved drivers can:

- Switch from the User panel to the Driver panel
- Set themselves **Active / Inactive** manually
- Receive booking requests assigned by the admin
- **Accept or reject** a booking
- Start a trip, mark it running, and complete it
- View earnings, earnings history and ride history

---

## 💾 Data Management

The system securely manages:

- User details & profile documents
- Car specifications
- Booking records (including driver details)
- Driver requests & approval status
- Driver earnings

This ensures organized storage, accurate record-keeping, and easy retrieval of data.

---

## 📄 Pages & Sections

### 🏠 Home Page

- Attractive banner with premium car imagery
- Promotional message for rental savings
- Quick access to explore cars

---

### 🧭 Rent (How It Works)

Explains the 3-step rental process:

1. Choose location
2. Select pickup date & time
3. Browse & book a car

---

### 💼 Services Section

- Affordable deals
- Best price guarantees
- 24/7 customer support

---

### 🚘 Ride Section

- Competitive pricing
- Flexible payment options
- 24/7 roadside assistance

---

### 🧾 Footer

- Quick navigation links
- Social media icons
- Copyright information

---

## 🔐 Authentication Pages

### 📝 Sign Up Page

- Clean pop-up form
- Secure registration
- Easy switch to sign-in for existing users

### 🔑 Sign In Page

- Secure login pop-up
- Quick account access

---

## 🧑 User Panel

### 👤 User Profile

- Personal & contact details
- License information
- Account status

### 📖 My Bookings

- View upcoming, running, completed, and cancelled bookings
- Professional booking **tracking UI**
- **Assigned driver details** shown on the booking card once the driver accepts
- **Download invoice**
- Easy booking management

### ✏️ Update Profile

- Edit personal details
- Address & emergency contact updates
- **Upload / update profile documents** (stored in the database for security and verification)

### 🚖 Become a Driver (Driver Request)

- Apply to become a driver directly from the User panel
- **Dynamic page** – after applying, the form is replaced with an application **tracking UI** that shows how far the request has reached
- Switch to the **Driver Panel** button appears only for **verified / approved drivers**

---

## 🛠️ Admin Panel (Dashboard)

### 📊 Admin Dashboard

- Total cars
- Total bookings
- Revenue overview
- Recent system activity

### ➕ Add Car

- Enter car name, type, price, seats, fuel type, image URL

### 🗂️ Manage Cars

- View, edit, delete vehicles
- Monitor availability & total bookings

### 📋 Manage Bookings

- Track all customer bookings
- View duration, amount, and status
- **Assign a driver manually** for "with driver" bookings via a pop-up card layout that lists all **verified & active** drivers

### 🧑‍✈️ Manage Drivers

- List of all driver requests
- View complete user details of each applicant
- **Document viewer modal** to verify uploaded documents
- Update request status (approve / reject)
- Professional card-based UI for quick confirmation

---

## 🚖 Driver Panel

### 📊 Driver Dashboard

- Connected with the database for live data
- **Active / Inactive toggle** to control availability manually
- Incoming booking requests assigned by the admin
- **Accept / Reject** options for each request
- Booking status controls: **Start Trip → Running → Complete**
- Payment is credited to the driver's earnings after the trip is completed

### 💰 Earnings & Earning History

- Total earnings overview
- Earning history of every completed ride
- Connected with the database

### 🚗 My Rides

- Complete ride history page

> 🎨 The Driver panel uses a colour theme consistent with the Admin and User panels.

---

## 🚗 Booking Flow

### 🟢 Available Cars

- Displays cars ready for rent
- Includes price, model, fuel type, seats, availability

### 📅 Booking Page

- Selected car details
- Pickup & return date selector
- **With Driver** option
- Easy booking confirmation

### 💳 Your Booking & Payment

- Rental summary
- Duration & total charges
- Tax calculation
- Final confirmation

### 🔄 Booking with Driver – Lifecycle

1. User books a car with the **"With Driver"** option
2. Admin sees the booking and **manually assigns** a verified, active driver
3. Driver receives the request on the dashboard and **accepts or rejects** it
4. On acceptance, the **driver details appear on the user's booking card**
5. Driver **starts the trip** → booking status becomes **Running**
6. Driver **completes the trip** → booking is marked **Completed** and the driver earning is added
7. User can download the invoice

---

## 🔄 Driver Request & Approval Flow

1. User uploads profile documents and opens **Become a Driver**
2. User submits the driver request → entry is created in the `driver_requests` table
3. User sees a **tracking UI** showing the application progress
4. Admin opens **Manage Drivers**, reviews user details and documents (document view modal)
5. Admin approves / rejects the request
6. A **PostgreSQL trigger** automatically updates the user's driver status in the users table
7. Approved driver sees the **"Switch to Driver Panel"** button

---

## 🗄️ Database Design (Highlights)

| Table / Feature        | Purpose                                                                                                                           |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `users`                | User profile, documents, and driver approval status                                                                               |
| `cars`                 | Vehicle details and availability                                                                                                  |
| `bookings`             | Booking records, including `with_driver`, `driver_id`, `driver_status`, `driver_earning`                                          |
| `driver_requests`      | Driver applications and their status (pending / approved / rejected)                                                              |
| **PostgreSQL Trigger** | Automatically syncs the approved status from `driver_requests` to the user's record, so a single admin action updates both tables |

### ⚙️ Why a Trigger?

Initially the admin only updated the `driver_requests` table, so the user's status was never marked as an approved driver and the _Switch to Driver Panel_ button did not show up. Using a **PostgreSQL trigger**, one update on the driver request now automatically updates the user table too – keeping the data consistent without extra frontend logic.

---

## 💳 Payment Integration

PrimeRides includes a secure online payment system powered by **Razorpay (Test Mode)**.

### 🔹 Features

- Secure online payment processing
- Razorpay test mode integration for safe transactions
- Automatic rental cost calculation before payment
- Payment confirmation after successful booking

### 🔹 How It Works

1. User selects a car and rental duration
2. System calculates total cost (including taxes)
3. User proceeds to payment
4. Razorpay payment gateway is opened
5. On successful payment, booking is confirmed and stored in the database

### 🔹 Test Payment Details

This project uses **Razorpay Test Mode**, so no real money is charged.

You can use Razorpay’s test credentials:

- Card Number: `4111 1111 1111 1111`
- Expiry Date: Any future date
- CVV: Any 3 digits
- OTP: `123456`

> ⚠️ Note: This is a demo payment system. No real transactions are processed.

---

## 📜 Policy Pages

- Return Policy
- Refund Policy
- Terms & Conditions
- Privacy Policy

These ensure transparency, fairness, and user trust.

---

## 🧰 Tech Stack

| Technology | Usage                                |
| ---------- | ------------------------------------ |
| HTML       | Structure                            |
| CSS        | Styling & Layout                     |
| JavaScript | Logic & Interactivity                |
| Supabase   | Database & Authentication            |
| PostgreSQL | Database, Triggers & Relational Data |
| Razorpay   | Payment Gateway (Test Mode)          |
| Vercel     | Deployment                           |

---

## 🚀 Development Journey

1. Finalized the old project and planned the **Driver Panel** addition
2. Decided on **Admin, User and Driver panels** plus a driver request table
3. Built full **document management** in the User panel (profile document upload, stored in the database)
4. Added the **Driver Request** page with a dynamic application-tracking UI
5. Created the `driver_requests` table and the **Manage Drivers** section in the Admin panel
6. Added full user details and a **document view modal** for admin verification, with status updates
7. Added a **Switch to Driver Panel** button for verified drivers
8. Debugged the issue where the button did not show for approved drivers – the admin was only updating the driver request table and not the user table
9. Learned **PostgreSQL triggers** and applied one to update both tables on a single action
10. Designed and built the Driver panel frontend
11. Added **booking with driver** (`with_driver`, `driver_id`, `driver_status`, `driver_earning` in the bookings table)
12. Connected the Driver dashboard to the database and added the **Active / Inactive** toggle
13. Chose **manual driver assignment** by admin, with a pop-up card listing verified, active drivers
14. Implemented driver **accept / reject** flow and displayed driver details to the user
15. Added driver details and fixed **invoice download** in My Bookings
16. Implemented trip status flow (**Start → Running → Complete**) and driver payment
17. Built **Earnings**, **Earning History** and **My Rides** pages
18. Improved UI of all three panels (professional tracking UI, admin confirmation cards, unified theme) with the help of AI
19. Customized and commented the JavaScript code with the help of AI
20. Final testing, mentor review and documentation

---

## 🌍 Live Project

🔗 **[https://primerides2.vercel.app](https://primerides.vercel.app)**

---

## 👨‍💻 Author

**Parvej Pinjari**
📧 Email: **[parvejpinjari007@gmail.com](mailto:parvejpinjari007@gmail.com)**
💻 GitHub: [https://github.com/Parvej-Developers](https://github.com/Parvej-Developers)

---

## ⭐ Show Your Support

If you like this project, please ⭐ star the repository!
