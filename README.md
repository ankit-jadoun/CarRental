# 🚗 CarRental – Full Stack Car Rental Application

A full-stack car rental web application that allows users to explore available cars, view vehicle details, and manage their bookings. Car owners can list vehicles, manage their inventory, and handle customer bookings through a dedicated owner dashboard.

Built with the MERN stack, this application provides a modern interface and a structured backend architecture.

---

## ✨ Features

### 👤 User Features
- User registration and login.
- Browse available rental cars.
- View detailed car information.
- Search cars based on availability and location.
- Book cars for selected dates.
- View and manage personal bookings.

### 🚘 Owner Features
- Dedicated owner dashboard.
- Add new cars with images and details.
- Manage listed vehicles.
- Update car availability.
- View and manage customer bookings.
- Dashboard with booking and vehicle information.

### 🔐 Security & Backend
- JWT-based authentication.
- Protected routes and authentication middleware.
- MongoDB database integration.
- ImageKit integration for image management.
- Environment variables for sensitive configuration.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Token (JWT) |
| HTTP Requests | Axios |
| Image Management | ImageKit |
| File Upload | Multer |
| Development Tools | Git, GitHub, ESLint |

---

## 📁 Project Structure

```text
CarRental/
│
├── client/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       │   └── owner/
│       ├── context/
│       ├── pages/
│       │   └── owner/
│       ├── App.jsx
│       ├── index.css
│       └── main.jsx
│
├── server/
│   ├── configs/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/ankit-jadaun/CarRental.git
```

```bash
cd CarRental
```

### 2. Setup Backend

Navigate to the server directory:

```bash
cd server
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the `server` directory:

```env
MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint
```

Start the backend:

```bash
npm run server
```

### 3. Setup Frontend

Open another terminal and navigate to the client directory:

```bash
cd client
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the `client` directory:

```env
VITE_CURRENCY=$
VITE_BASE_URL=http://localhost:3000
```

Start the frontend:

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:5173
```

---

## 🔑 Environment Variables

The project uses environment variables to manage application configuration and sensitive credentials.

| Variable | Description |
|---|---|
| MONGODB_URI | MongoDB connection string |
| JWT_SECRET | Secret key for JWT authentication |
| IMAGEKIT_PUBLIC_KEY | ImageKit public API key |
| IMAGEKIT_PRIVATE_KEY | ImageKit private API key |
| IMAGEKIT_URL_ENDPOINT | ImageKit URL endpoint |
| VITE_CURRENCY | Currency symbol displayed in frontend |
| VITE_BASE_URL | Backend API base URL |

**Note:** Never upload actual `.env` files or private credentials to GitHub.

---

## 🚀 Future Improvements

- Online payment gateway integration.
- Advanced car search and filtering.
- User reviews and ratings.
- Email notifications for booking updates.
- Improved analytics and reporting.
- Enhanced mobile responsiveness.

---

## 👨‍💻 Author

**Ankit Jadaun**

GitHub: [@ankit-jadaun](https://github.com/ankit-jadaun)

---

## ⭐ Support

If you find this project interesting, consider giving it a star ⭐ on GitHub.

Suggestions and contributions are always welcome!