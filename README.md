# 🌿 FoodBridge – Smart Food Rescue Platform

**Connecting food donors with NGOs to reduce food waste and support communities in need.**

FoodBridge is a web-based food rescue platform designed to connect restaurants, individuals, and food donors with NGOs and volunteers. It helps manage surplus food donations and makes food distribution more organized and accessible.

## 🚀 Live Demo

- **Frontend:** https://foodbridge-frontend-jgzo.onrender.com
- **Backend API:** https://foodbridge-sa1r.onrender.com
- **Food Posts API:** https://foodbridge-sa1r.onrender.com/api/food

## ✨ Key Features

- **User Authentication:** Secure registration and login using JWT authentication.
- **Role-Based Access:** Separate roles for Donors, NGOs, Volunteers, and Admins.
- **Food Donation Management:** Donors can create and manage food donation posts.
- **Food Listing:** Browse and filter available food donations.
- **Smart NGO Matching:** Matching logic based on distance and trust scores.
- **Freshness Tracking:** Food freshness monitoring with a live timer.
- **Trust Score System:** User trust scores and achievement badges.
- **REST API:** Backend APIs for authentication and food management.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| Authentication | JSON Web Token (JWT) |
| API | REST API |
| Deployment | Render |
| Version Control | Git & GitHub |

## 📁 Project Structure

```text
FoodBridge/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── styles/
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/24A31A4627/FoodBridge.git
cd FoodBridge
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Start the backend:

```bash
npm start
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the frontend folder:

```env
REACT_APP_API_URL=http://localhost:5000
```

Start the frontend:

```bash
npm start
```

The frontend will run locally at `http://localhost:3000`.

**Note:** Never commit `.env` files, database passwords, or secret keys to GitHub.

## ☁️ Deployment

FoodBridge is deployed using Render.

- **Backend:** Render Web Service
- **Frontend:** Render Static Site
- **Database:** MongoDB Atlas

The frontend communicates with the deployed backend through the configured API URL.

## 🔮 Future Enhancements

- Google Maps integration for location-based food discovery.
- Interactive food donation heatmaps.
- Complete food pickup and delivery workflow.
- Real-time notifications for donors and NGOs.
- Enhanced analytics and reporting dashboard.

## 🎯 Project Objective

The main objective of FoodBridge is to reduce food wastage by creating a connection between food donors and organizations that distribute food to people in need.

By using web technologies and smart matching logic, FoodBridge aims to make food donation and distribution more efficient, transparent, and accessible.

## 👩‍💻 Developed By

**Punyamanthula Vineetha Satya**

B.Tech – Computer Science and Engineering

GitHub: https://github.com/24A31A4627

---

**🌱 FoodBridge – Share Food, Spread Hope, Reduce Waste!**
