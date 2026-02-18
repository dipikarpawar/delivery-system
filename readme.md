Delivery Management System
---------------------------
A lightweight, zero-budget backend built with Python and Flask. This system manages the flow of food delivery from the restaurant to the customer’s doorstep using real-time driver tracking.

Key Features
---------------------------
1. Smart Dispatch: Automatically finds the nearest available delivery boy using Redis.

2. Real-time Status: Track if drivers are Available, Busy, Offline, or Suspended.

3. Proof of Delivery: Drivers upload photos upon delivery (stored securely via Cloudinary).

4. Instant Alerts: Free push notifications via Firebase to notify drivers of new orders.

5. Order Snapshots: Saves exactly what was ordered and the price at that moment.

The Tech Stack
---------------------------
Backend: Flask (Python)
Database: PostgreSQL
Caching/Map: Upstash (Redis)
Image Storage: Cloudinary
Notifications: Firebase (FCM)

Project Structure
---------------------------
Plaintext
delivery_management_system/
├── app/
│   ├── routes/          # API Endpoints (Driver, Restaurant, Customer)
│   ├── services/        # Logic for Redis, Cloudinary, and Firebase
│   ├── models.py        # Database Schema
│   └── __init__.py      # App Initialization
├── run.py               # Start the server
├── config.py            # Configuration & Env variables
└── requirements.txt     # Python Dependencies

Local Setup
---------------------------
1. Clone the project
Bash
git clone https://github.com/yourusername/delivery-management-system.git
cd delivery-management-system

2. Create a Virtual Environment
Bash
python -m venv venv
# Activate it:
# Windows: venv\Scripts\activate
# Mac/Linux: source venv/bin/activate

3. Install Dependencies
Bash
pip install -r requirements.txt

4. Configure Environment Variables
Create a .env file in the root folder and add your keys:

Code snippet
DATABASE_URL=your_supabase_url
REDIS_URL=your_upstash_url
CLOUDINARY_URL=your_cloudinary_url
FIREBASE_KEY=your_firebase_json_path

5. Run the App
Bash
python run.py
The server will start at http://127.0.0.1:5000.

Use Cases
---------------------------
Restaurants: Send order details to the system via API.

Drivers: Update GPS location and accept/reject incoming delivery pings.

Admins: Manage driver status (e.g., suspending a driver for bad behavior).