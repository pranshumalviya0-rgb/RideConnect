# 🚖 RideConnect — Real-Time Ride Booking Platform

RideConnect is a full-stack, real-time ride booking web application that connects passengers with nearby drivers. The system allows users to request rides, drivers to accept them, and both parties to track the trip in real time.

This project demonstrates modern web development practices including REST APIs, real-time communication, authentication, and scalable architecture.

---

## 📌 Table of Contents

- Overview
- Features
- Tech Stack
- System Workflow
- User Roles
- Project Structure
- Installation & Setup
- Environment Variables
- API Overview
- Real-Time Communication
- Security
- Future Enhancements
- License
- Author

---

## 🧭 Overview

RideConnect simulates an on-demand transportation service where:

1. A passenger requests a ride
2. Nearby drivers receive the request
3. A driver accepts the trip
4. Live tracking begins
5. Ride starts and completes
6. Status updates sync in real time

The platform focuses on real-time interaction between users and drivers using WebSockets.

---

## ✨ Features

### 👤 Passenger Features

- User registration and login
- Select pickup and destination locations
- Request a ride
- View available vehicle options
- Real-time driver assignment
- Live ride tracking
- Ride status notifications
- Cancel ride option

---

### 🚗 Driver (Captain) Features

- Driver account registration and login
- Go online/offline
- Receive nearby ride requests
- Accept or reject rides
- View passenger details
- Navigate to pickup point
- Start and end trips

---

### ⚡ Real-Time Features

- Instant ride request notifications
- Live driver location updates
- Ride status synchronization
- Event-based communication using WebSockets
- Seamless interaction between passenger and driver apps

---

## 🧰 Tech Stack

### Frontend

- React (Vite)
- Tailwind CSS
- React Router
- Context API (State Management)
- Axios
- Socket.io Client

---

### Backend

- Node.js
- Express.js
- MongoDB with Mongoose
- Socket.io
- JWT Authentication
- bcrypt (Password Hashing)

---

### Database

MongoDB is used to store:

- User data
- Driver data
- Ride information
- Trip status

---

## 🔄 System Workflow

### Passenger Flow

1. User logs in or registers
2. Enters pickup and destination
3. Requests a ride
4. System finds nearby drivers
5. Driver accepts request
6. Passenger receives driver details
7. Ride begins
8. Ride completes at destination

---

### Driver Flow

1. Driver logs in
2. Sets status to online
3. Receives ride request notifications
4. Accepts a ride
5. Navigates to passenger
6. Starts trip
7. Ends trip after reaching destination

---

## 👥 User Roles

### Passenger

- Book rides
- Track driver location
- Monitor trip progress

### Driver

- Accept ride requests
- Manage trip lifecycle
- Share real-time location

---

## 📁 Project Structure

