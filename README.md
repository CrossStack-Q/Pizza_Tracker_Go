# 🍕 Pizza Track — Real-Time Pizza Tracking App (Golang + SSE)

A full-stack real-time pizza ordering and tracking web application built using Go (Golang), Gin, GORM, and Server-Sent Events (SSE).

Customers can place pizza orders and track their status live, while admins manage everything through a secure dashboard.

## 📸 Project Screenshots
(Replace these links with real images)

Customer Interface:
https://dummyimage.com/800x400/000/fff.png&text=Customer+UI+Screenshot

Real-Time Tracker:
https://dummyimage.com/800x400/111/fff.png&text=Order+Tracker

Admin Dashboard:
https://dummyimage.com/800x400/333/fff.png&text=Admin+Dashboard

## 🔥 Features

Customer Features:
- Place pizza orders (name, phone, address, pizzas list)
- Unique tracking page
- Live status updates via SSE
- Status flow: Order Placed → Preparing → Baking → Quality Check → Ready

Admin Features:
- Secure login/logout
- Manage active orders
- Real-time new order notifications
- Update status with SSE broadcast
- View detailed order items

## 🧱 Tech Stack
Backend: Go, Gin, GORM, SSE, gin-sessions, validator, shortid, bcrypt  
Frontend: HTML, CSS, Vanilla JS for SSE  

## 🗄 Database Models
Order, OrderItem, Admin/User

## 🔗 Real-Time Architecture
SSE using Broker pattern with RWMutex for safe concurrent broadcasting.

## 🧩 Backend Flowchart
https://dummyimage.com/900x500/555/fff.png&text=Backend+Flowchart

## 🎥 Demo Video
https://www.youtube.com/watch?v=VIDEO_ID

## 📁 Suggested Structure
/cmd/server  
/internal/models  
/internal/controllers  
/internal/services  
/internal/repositories  
/internal/sse  
/web/templates  
/web/static  

## 🚀 Running
git clone repo  
go mod tidy  
go run cmd/server/main.go

## 📚 Future Enhancements
Dark mode, WebSockets, Delivery tracking, Order history.

