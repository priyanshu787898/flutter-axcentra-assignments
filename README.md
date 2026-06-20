# ShopEasy - Flutter E-Commerce Application

## Overview

ShopEasy is a modern e-commerce mobile application built using Flutter and Firebase. The application provides a complete online shopping experience, allowing users to browse products, manage their cart, place orders, track purchases, communicate with support, and manage their profile through a clean and user-friendly interface.

The project demonstrates the implementation of real-world e-commerce functionalities while leveraging Firebase services for authentication, database management, and real-time updates.

---

## Features

### User Authentication

* Secure user registration and login using Firebase Authentication
* Persistent user sessions
* Logout functionality
* Authentication-based access control

### Product Browsing

* Product listing with images and details
* Category-based navigation
* Search functionality
* Trending and recommended product sections
* Responsive product cards

### Shopping Cart

* Add products to cart
* Update product quantities
* Remove products from cart
* Dynamic price calculations
* Order summary with delivery charges

### Order Management

* Place orders securely
* Real-time order tracking
* Order status updates
* Expandable order details
* Automatic cart clearing after successful order placement

### Real-Time Chat Support

* User-to-admin messaging
* Real-time message updates
* Auto-scroll functionality
* Timestamp support
* Modern chat interface

### User Profile

* View user information
* Account management
* Secure logout

---

## Technology Stack

### Frontend

* Flutter
* Dart

### Backend & Database

* Firebase Authentication
* Cloud Firestore
* Firebase Cloud Messaging

### Development Tools

* Android Studio
* VS Code
* Git & GitHub

---

## Project Structure

```text
lib/
│
├── screens/
│   ├── login_screen.dart
│   ├── signup_screen.dart
│   ├── home_screen.dart
│   ├── cart_screen.dart
│   ├── orders_screen.dart
│   ├── chat_screen.dart
│   └── profile_screen.dart
│
├── models/
│   ├── product_model.dart
│   ├── cart_model.dart
│   └── order_model.dart
│
├── services/
│   ├── auth_service.dart
│   ├── firestore_service.dart
│   └── notification_service.dart
│
├── widgets/
│   ├── product_card.dart
│   ├── order_card.dart
│   └── custom_widgets.dart
│
└── main.dart
```

---

## Firebase Integration

### Authentication

Firebase Authentication is used for:

* User Registration
* User Login
* Session Management
* Access Control

### Cloud Firestore

Firestore stores:

* User Information
* Product Data
* Cart Data
* Orders
* Chat Messages

### Firebase Cloud Messaging

Used for:

* Push Notifications
* Order Updates
* User Alerts

---

## Installation and Setup

### Prerequisites

* Flutter SDK
* Android Studio or VS Code
* Firebase Project
* Android Emulator or Physical Device

### Clone the Repository

```bash
git clone https://github.com/your-username/shopeasy.git
cd shopeasy
```

### Install Dependencies

```bash
flutter pub get
```

### Configure Firebase

1. Create a Firebase project.
2. Register your Android application.
3. Download `google-services.json`.
4. Place the file inside:

```text
android/app/google-services.json
```

### Run the Application

```bash
flutter run
```

For release mode:

```bash
flutter run --release
```

---

## Application Flow

1. User signs up or logs in.
2. User browses available products.
3. Products are added to the cart.
4. User reviews cart and places an order.
5. Order details are stored in Firestore.
6. User tracks orders from the Orders section.
7. User can communicate with support through chat.
8. User manages account information through Profile.

---

## Security Features

* Firebase Authentication-based access control
* User-specific order visibility
* Protected chat functionality
* Firestore security rules
* Secure data handling

---

## Error Handling

The application includes:

* Network error handling
* Authentication error messages
* Order placement validation
* Empty state handling
* User-friendly feedback dialogs

---

## Learning Outcomes

This project helped strengthen skills in:

* Flutter Application Development
* Firebase Authentication
* Cloud Firestore Integration
* Real-Time Database Operations
* State Management
* Mobile UI/UX Design
* Error Handling and Debugging
* RESTful and Cloud-Based Architecture Concepts

---

## Future Enhancements

* Online payment gateway integration
* Product reviews and ratings
* Wishlist functionality
* Admin dashboard
* Order cancellation and return management
* Advanced notifications
* Multi-vendor support

---

## Author

**Priyanshu Thakur**

Computer Science Student | Flutter Developer

This project was developed as a practical implementation of modern mobile application development concepts using Flutter and Firebase.
