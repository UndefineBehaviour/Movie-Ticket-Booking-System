# 🎬 Movie Ticket Booking System

A desktop **Movie Ticket Booking System** built with **Python (Tkinter)** and **MongoDB** to perform complete CRUD (Create, Read, Update, Delete) operations. This application provides a colorful, responsive graphical user interface for managing movie ticket reservations quickly and efficiently.

---

## ✨ Features

* **➕ Add New Bookings:** Enter movie title, customer name, and seat details to create a new reservation.
* **✏️ Update Bookings:** Modify existing ticket records seamlessly from the interface.
* **🗑️ Delete Bookings:** Remove unwanted or canceled bookings with a single click.
* **📋 View All Bookings:** Display all stored ticket records cleanly in a structured table view.
* **🎨 Colorful & Responsive UI:** Adapts smoothly to fullscreen and different window sizes with a clean, user-friendly layout.

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Programming Language** | Python 3 |
| **GUI Framework** | Tkinter (Standard Python GUI library) |
| **Database** | MongoDB |
| **Database Driver** | PyMongo |

---

## 🚀 Getting Started

### Prerequisites

* **Python 3.x** installed on your system
* **MongoDB Community Server** installed and running locally

### 1. Clone the Repository

```bash
git clone https://github.com/UndefineBehaviour/Movie-Ticket-Booking-System.git
cd Movie-Ticket-Booking-System
```

### 2. Install Dependencies

Install the required `pymongo` driver using `pip`:

```bash
pip install pymongo
```

### 3. Start the MongoDB Server

Ensure your local MongoDB instance is up and running on the default port:

```text
mongodb://localhost:27017/
```

### 4. Run the Application

Launch the GUI application by running:

```bash
python MongoDBGUI.py
```

---

## ⚙️ How It Works

1. **Launch** the application (`MongoDBGUI.py`).
2. **Enter** the movie, customer, and seat details into the booking form.
3. **Select** an action (**Add**, **Update**, **Delete**, or **View**) to manage records.
4. **Sync** automatically with the local MongoDB database for persistent storage and instant retrieval.

---

## 📸 Screenshots

### Main Booking Interface
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/b3eb2e5b-09e2-4217-8294-b37df69304b5" />

### Bookings Table & Management View
<img width="1918" height="816" alt="Image" src="https://github.com/user-attachments/assets/6179061e-74f9-471f-bf35-f2bc032b298a" />
