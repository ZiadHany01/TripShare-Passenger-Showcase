<p align="center">
  <img src="https://github.com/user-attachments/assets/54ccf5cf-888a-429d-8d85-6909c929bc13" alt="TripShare Banner" width="100%">
</p>

<h1 align="center"> TripShare</h1>

TripShare is a dynamic transportation mobile application that connects passengers who share similar routes and travel needs.

Unlike traditional transportation systems that depend on fixed schedules, TripShare introduces a dynamic trip creation system where passenger requests are grouped together. Once enough compatible passengers are matched, the system creates an optimized trip with the suitable bus capacity.

The application provides passengers with a complete transportation experience including booking seats, real-time driver tracking, invitations, payments, and trip ratings.

---

# 📱 Overview

TripShare consists of two mobile applications:

## Passenger Application

Allows users to:

- Create and manage their accounts.
- Search and request trips.
- Book available seats.
- Invite other passengers to join their trip.
- Track the driver in real time.
- Complete payments.
- Rate completed trips.

## Driver Application

Allows drivers to:

- Manage assigned trips.
- Share live location updates.
- Track trip progress.
---
# 📸 Screenshots

## Passenger Application
<p align="center">
<img width="250" alt="Screenshot_1778498025" src="https://github.com/user-attachments/assets/45f81793-4286-4f44-b930-ee8442632507" />  
<img width="250" alt="Screenshot_1778498025" src="https://github.com/user-attachments/assets/4707df3f-3e79-4f66-a0f8-9c4d272d20a7" />
<img width="250" alt="Screenshot_1778498025" src="https://github.com/user-attachments/assets/2d69a232-88ea-4a24-b19f-1c073684a3dd" />
<img width="250" alt="Screenshot_1778498025" src="https://github.com/user-attachments/assets/cb816de1-14f2-48ce-b564-ac4582d21f71" />
<img width="250" alt="Screenshot_1778498025" src="https://github.com/user-attachments/assets/c86b74e7-3847-46d7-8e51-be0b3d5fd19f" />
<img width="250" alt="Screenshot_1778498025" src="https://github.com/user-attachments/assets/ce2017f7-467c-48f1-82da-4a590ccee9b2" />

  
</p>

---

# 🎥 Demo Video

A walkthrough of the main passenger flow, including:

- Trip request.
- Seat booking.
- Invitation flow.
- Payment process.

▶️ Watch the demo:

[TripShare Demo Video](https://drive.google.com/drive/folders/1EiMhZ8dh3x5g30i5a4Uv_wuMdP8utQLJ?usp=sharing)

---

# ✨ Key Features

## 🔐 Authentication

- User registration and login.
- Secure session handling.
- User profile management.

---

## 🚌 Dynamic Trip Booking

TripShare uses a dynamic matching approach instead of fixed transportation schedules.

Passengers submit their trip requirements, and the system groups compatible requests together.

When enough compatible passengers are found:

- A trip is created automatically.
- Suitable bus capacity is selected.
- Seats become available for booking.

---

## 💺 Seat Booking

Passengers can:

- View available seats.
- Select preferred seats.
- Confirm their booking.

The booking flow keeps seat availability synchronized with the backend.

---

## 📍 Real-Time Live Tracking

Passengers can track their assigned driver during active trips.

Implemented using:

- SignalR for real-time communication.
- Google Maps for visualization.
- Live location streaming.

The driver location is sent to the backend and delivered instantly to passengers without continuous API polling.

---

## 🤝 Invitation System

Passengers can invite friends to join their trip.

The invitation flow includes:

- Sending invitations in real time.
- Accepting or rejecting invitations.
- Adding passenger pickup and drop-off locations.
- Updating trip information.

---

## 💳 Payment Integration

Integrated payment workflow using Stripe.

Features include:

- Creating payment intents.
- Processing secure payments.
- Linking payments with trips.
- Handling cancellation and refund scenarios.

---

## ⭐ Trip Rating

Passengers can rate completed trips and provide feedback about their transportation experience.

---

## 🔔 Notifications (Future Feature)

Prepared module for future notification functionality:

- User alerts.
- Trip updates.
- Invitation notifications.
- Important application events.
---
# 🏗️ Architecture

TripShare follows a **Modular Feature-Based Architecture** approach focused on scalability, maintainability, and clear separation between application modules.

The project is organized into:

- **Core Layer:** Contains reusable services, API configuration, dependency management, themes, and utilities.
- **Shared Layer:** Contains reusable components shared between multiple features.
- **Features Layer:** Contains independent modules where each feature manages its own data handling, state management, views, and widgets.

This structure allows adding new features easily while keeping the codebase organized and maintainable.

---

# 📂 Project Structure

```text
lib
│
├── constants
│
├── core
│   ├── api
│   ├── helper
│   ├── locator
│   ├── services
│   ├── theme
│   └── utils
│
├── shared
│
├── features
│   ├── auth
│   ├── home
│   ├── book_seat
│   ├── invitation
│   ├── live_tracking
│   ├── notifications
│   ├── profile
│   ├── rating
│   └── trips
│
├── root.dart
└── main.dart
```
---

# 📁 Feature Structure

```text
features
│
└── live_tracking
    │
    ├── data
    │   ├── bloc
    │   ├── repo
    │   └── models
    │
    ├── views
    │
    └── widgets
```
---

# 🚧 Engineering Challenges & Solutions

Building TripShare involved solving several real-world engineering challenges related to real-time communication, location services, and dynamic transportation workflows.

---
## 🚌 Dynamic Trip Matching

### Challenge

Traditional transportation applications usually depend on fixed routes and schedules, which may result in inefficient trips and unused seats.

### Solution

Implemented a dynamic trip workflow where passenger requests are collected and matched based on similar routes.

When enough compatible passengers are found:

- The system creates a trip.
- The suitable bus capacity is selected.
- Passengers can continue the booking process.

This approach improves seat utilization and creates a more flexible transportation experience.

---

## 📍 Real-Time Driver Tracking

### Challenge

Providing passengers with accurate live driver location updates while avoiding continuous API requests.

### Solution

Implemented real-time communication using:

- SignalR for instant location updates.
- Google Maps for displaying driver movement.
- Location streams for updating markers dynamically.

The driver application sends location updates to the backend, and passengers receive updates instantly through SignalR.

---

## 🗺️ Advanced Map Handling

### Challenge

Managing multiple map elements while keeping the user experience smooth:

- Driver marker.
- Pickup locations.
- Drop-off locations.
- Trip routes.

### Solution

Created dedicated map services responsible for:

- Marker management.
- Route drawing.
- Polyline updates.
- Driver location synchronization.
- ETA calculation.

This keeps map logic separated from UI components.

---

## 🤝 Real-Time Invitation Flow

### Challenge

Allowing passengers to invite others while keeping trip information synchronized between users.

### Solution

Implemented an invitation system that supports:

- Sending invitations.
- Receiving real-time invitation events.
- Accepting or rejecting invitations.
- Adding additional passenger locations.
- Updating trip data after joining.

---

## 💳 Payment Workflow Handling

### Challenge

Managing payment operations while keeping trip status synchronized.

### Solution

Implemented a Stripe payment workflow that handles:

- Creating payment intents.
- Confirming successful payments.
- Linking payment information with trips.
- Handling cancellation and refund scenarios.

---
# 🛠️ Technologies & Tools

TripShare was built using modern mobile development technologies to provide a scalable and reliable transportation experience.

---

## 📱 Mobile Development

- Flutter
- Dart
- Flutter Bloc / Cubit for state management
- Material Design components

---

## 🌐 Networking & Backend Communication

- REST APIs for client-server communication.
- Dio for handling HTTP requests.
- SignalR for real-time communication.

---

## 🗺️ Maps & Location Services

- Google Maps SDK for map visualization.
- Real-time location tracking.
- Route and polyline rendering.
- Driver movement synchronization.

---

## 💳 Payment

- Stripe Payment Integration.
- Secure payment intent workflow.

---

# 📦 Main Packages Used

| Package | Purpose |
|---|---|
| flutter_bloc | State management using Bloc and Cubit patterns |
| dio | API communication and HTTP requests |
| signalr_netcore | Real-time communication with backend SignalR Hub |
| google_maps_flutter | Google Maps integration |
| flutter_polyline_points | Route polyline generation |
| flutter_stripe | Stripe payment integration |
| get_it | Dependency injection and service location |
| shared_preferences | Local storage for user preferences |
 

---

# 🔄 Application Flow

## 1. User Authentication

The user starts by creating an account or logging in.

The application handles:

- Authentication requests.
- User session management.
- Token handling.

---

## 2. Trip Request

The passenger selects:

- Pickup location.
- Destination.
- Required trip information.

The request is sent to the backend where it participates in the dynamic matching system.

---

## 3. Trip Creation

When enough compatible passengers are found:

- A trip is created.
- A suitable bus capacity is assigned.
- Passengers can proceed with seat booking.

---

## 4. Seat Booking

Passengers can:

- View available seats.
- Select seats.
- Confirm their booking.

The booking status is synchronized with the backend.

---

## 5. Invitation Flow

During the trip preparation stage, passengers can invite friends.

The invited passenger receives a real-time invitation.

After accepting:

- Pickup and destination locations are added.
- Trip information is updated.

---

## 6. Live Trip Tracking

During an active trip:

- Driver location is continuously sent to backend.
- Passengers receive updates through SignalR.
- Google Maps updates the driver's position in real time.

---

## 7. Payment

Passengers complete payment through Stripe.

After successful payment:

- Payment information is linked to the trip.
- The booking process continues.

---

## 8. Trip Completion & Rating

After completing the trip:

- The trip status is updated.
- Passengers can rate their experience.

---

# 🔮 Future Improvements

Planned improvements include:

- Push notifications integration.
- Improved offline handling.
- Additional analytics and reporting.
---

# 👨‍💻 Developer

## Ziad Hany

Flutter Developer focused on building scalable and maintainable mobile applications.

Focused on:

- Flutter & Dart.
- Mobile architecture.
- State management.
- Real-time applications.

---

# 📌 Project Status

🚧 Graduation Project

A complete transportation solution demonstrating dynamic trip matching, real-time tracking, invitation flows, and payment integration.
