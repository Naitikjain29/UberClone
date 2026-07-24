# 🚖 Uber Clone

A full-stack Uber Clone built using the MERN Stack. This project replicates the core functionality of Uber, allowing users to book rides and drivers to accept ride requests with real-time updates.

## 🚀 Features

### User
- User Authentication (JWT)
- Register & Login
- Book a Ride
- Select Pickup & Destination
- Fare Estimation
- Ride History
- Live Ride Tracking

### Driver (Captain)
- Driver Authentication
- Accept/Reject Ride Requests
- Online/Offline Status
- Live Location Sharing
- Complete Ride

### General
- Real-Time Communication with Socket.io
- Secure REST APIs
- Responsive UI
- MongoDB Database

## 🛠️ Tech Stack

**Frontend**
- React.js
- React Router
- Redux Toolkit
- Tailwind CSS
- Axios
- Socket.io Client

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Bcrypt.js
- Socket.io

## 📁 Project Structure

```
uber-clone/
├── client/
├── server/
├── README.md
└── package.json
```

## ⚙️ Installation

```bash
git clone https://github.com/your-username/uber-clone.git

cd uber-clone

# Install frontend
cd client
npm install

# Install backend
cd ../server
npm install
```

## ▶️ Run the Project

### Backend

```bash
npm run dev
```

### Frontend

```bash
cd client
npm run dev
```

## 🔐 Environment Variables

Create a `.env` file in the `server` folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

## 📌 Future Enhancements

- Online Payments
- Ride Scheduling
- Driver Ratings & Reviews
- Push Notifications
- Admin Dashboard

## 👨‍💻 Author

**Naitik Jain**
