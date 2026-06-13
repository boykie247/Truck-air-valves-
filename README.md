# Truck & Trailer Air Valves - Full Stack Platform

A comprehensive e-commerce and service management platform for truck and trailer air valve reconditioning services.

## 🚀 Features

- **Landing Page** - Modern, responsive design showcasing services
- **Service Catalog** - Detailed product pages with specifications
- **Quote System** - Dynamic form with brand/component selection
- **Admin Dashboard** - Manage submissions, quotes, and inventory
- **Email Notifications** - Automated confirmations and alerts
- **24/7 Emergency Response** - Request roadside assistance
- **Responsive Design** - Mobile-first, works on all devices
- **Security** - Input validation, rate limiting, CORS protection

## 📋 Tech Stack

### Frontend
- React 18
- Tailwind CSS
- Axios for API calls
- React Router for navigation

### Backend
- Node.js & Express.js
- MongoDB
- Mongoose ORM
- Nodemailer for email service
- JWT for authentication

### DevOps
- Docker & Docker Compose
- GitHub Actions CI/CD

## 🛠 Installation

### Prerequisites
- Node.js 16+
- MongoDB or MongoDB Atlas
- npm or yarn

### Setup

```bash
# Clone the repository
git clone https://github.com/boykie247/Truck-air-valves-.git
cd Truck-air-valves-

# Install all dependencies
npm run install:all

# Create environment files
cp server/.env.example server/.env
cp client/.env.example client/.env

# Update .env with your configuration
# (Database URI, Email credentials, API keys, etc.)

# Start development servers
npm run dev
```

## 📁 Project Structure

```
truck-air-valves/
├── client/                 # React frontend
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.js
│   │   └── index.js
│   ├── package.json
│   └── .env.example
├── server/                 # Express backend
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── index.js
│   ├── package.json
│   └── .env.example
├── docker-compose.yml
├── .github/workflows/
├── package.json
└── README.md
```

## 🔧 Environment Variables

See `.env.example` files in `server/` and `client/` directories.

## 🐳 Docker Setup

```bash
# Build and run with Docker Compose
docker-compose up --build

# Application will be available at:
# Frontend: http://localhost:3000
# Backend: http://localhost:5000
```

## 📞 Support

For support, email support@truckairvalves.com or call 24/7.

---

**Built with ❤️ for heavy commercial vehicle professionals**
