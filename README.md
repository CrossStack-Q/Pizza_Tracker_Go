# 🍕 Pizza Track  
### Real-Time Pizza Ordering & Tracking System (Golang + Gin + SSE)

Pizza Track is a full-stack real-time pizza ordering and tracking web application built using Golang, Gin, GORM, and Server-Sent Events (SSE).

Customers can place orders and track their pizza status live.  
Admins can manage all orders through a secure dashboard with real-time notifications.

------------------------------------------------------------

## 📸 Screenshots  
(Replace these with real images)

Customer Interface:  
https://dummyimage.com/800x400/000/fff.png&text=Customer+UI

Live Order Tracking:  
https://dummyimage.com/800x400/222/fff.png&text=Order+Tracking+Page

Admin Dashboard:  
https://dummyimage.com/800x400/444/fff.png&text=Admin+Dashboard

------------------------------------------------------------

## 🚀 Features Overview

Customer Features:
- Submit personal details & multiple pizza items
- Unique tracking ID
- Real-time order tracking via SSE
- Order status flow: Order Placed → Preparing → Baking → Quality Check → Ready

Admin Dashboard Features:
- Secure login (gin-sessions)
- View active/pending orders
- Real-time "New Order" notifications
- Update order status instantly via SSE
- View pizza items & special notes

------------------------------------------------------------

## 🧱 Tech Stack

Backend:
- Golang, Gin, GORM
- SSE (Real-time events)
- gin-sessions
- go-playground/validator
- shortid
- bcrypt
- sync.RWMutex

Frontend:
- HTML, CSS
- Vanilla JavaScript (SSE listeners)

------------------------------------------------------------

## 🗄 Database Models (GORM)

Order:
- ID (ShortID)
- CustomerName, Phone, Address
- Status, CreatedAt
- OrderItems (one-to-many)

OrderItem:
- PizzaName
- Size
- SpecialInstructions
- OrderID (FK)

Admin:
- Username
- PasswordHash

------------------------------------------------------------

## 🔗 SSE Architecture (Broker Pattern)

The Broker manages:
- Connected clients
- Per-order event channels
- Broadcasting updates to:
  - Customer Tracking UI
  - Admin Dashboard

Concurrency handled using sync.RWMutex.

------------------------------------------------------------

## 🧩 Backend Flowchart  
(Replace with real image)
https://dummyimage.com/900x500/555/fff.png&text=Backend+Flowchart

------------------------------------------------------------

## 🎥 YouTube Demo  
https://www.youtube.com/watch?v=VIDEO_ID

------------------------------------------------------------

## 📁 Project Structure (Suggested)

cmd/server/main.go  
internal/models  
internal/controllers  
internal/services  
internal/repositories  
internal/sse  
web/templates  
web/static  

------------------------------------------------------------

## 🛠 Setup Instructions

1. Clone:
git clone https://github.com/yourname/pizza-track

2. Install deps:
go mod tidy

3. Run server:
go run cmd/server/main.go

------------------------------------------------------------

## 📚 Future Enhancements
- WebSocket Support
- Dark Mode UI
- Delivery Tracking Map
- Admin Analytics
- Mobile Responsive UI

------------------------------------------------------------
