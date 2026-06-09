# 🎵 Spotify Backend API

A production-ready, structured backend REST API clone for a Spotify-like application. Built using Node.js, Express.js, and MongoDB following the clean **MVC (Model-View-Controller)** architecture pattern.

---

## 📂 Project Structure

The project is organized cleanly into modular directories under the `src/` folder:

- **`controller/`**: Contains the core business logic handlers (`authController`, `musicController`).
- **`db/`**: Handles database connection configurations.
- **`middlewares/`**: Implements custom request filters (e.g., Auth verification, Multer configurations).
- **`models/`**: Defines schemas for data entities (`User`, `Music`, `Album`).
- **`routes/`**: Maps standard HTTP request endpoints to specific controllers.
- **`services/`**: Abstracted logic handlers for third-party tools or heavy utilities.

---

## 🚀 Features Implemented

- **Secure User Authentication:** Implemented secure user registry, login, and stateless logout flows using session cookies or HTTP tokens.
- **Robust Media Upload Setup:** Ready to process dynamic audio files and graphical album artwork via custom storage routing.
- **Data Schemas Layer:** Dedicated database schemas mapping relationships between Users, individual Songs (Music), and aggregated Music Albums.

---

## 🛠️ Tech Stack Used

- **Runtime Environment:** Node.js
- **Backend Framework:** Express.js
- **Architecture Style:** MVC (Model-View-Controller)
- **Primary Packages:** `express`, `jsonwebtoken`, `multer`, `cookie-parser` `mongoose` 

---

## 🔌 API Reference Blueprint

### 🔐 Authentication Endpoints (`/src/routes/auth.routes.js`)

All auth endpoints are structurally prefixed under the `/api/auth` root route.

| HTTP Method | Request URI | Functionality | Controller Handler | Access |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Registers a unique user to the database | `registerUser` | Public |
| `POST` | `/api/auth/login` | Validates credentials and returns JWT session | `loginUser` | Public |
| `POST` | `/api/auth/logout` | Clears active authentication tokens | `logoutUser` | Public |

### 🎵 Music & Album Endpoints (`/src/routes/music.routes.js`)

These endpoints manipulate tracks and media structures.

- `GET /api/music` - Fetches active database music tracks.
- `POST /api/music/upload` - Secure channel to parse media uploads into state blocks.

---

## ⚙️ Local Installation & Setup

Follow these exact terminal execution rules to spin up this project locally:

### 1. Clone the repository down
```bash
git clone [https://github.com/saloni873/spotify-backend.git]
```
2. Setup environment keys
Create a .env file directly inside the root project directory (alongside package.json):

```bash
PORT=3000
DATABASE_URL=your_database_connection_string
JWT_SECRET=your_system_wide_secret_token
```
3. Install packages and boot the system
```Bash
# Install node dependency trees
npm install

# Run backend engine in execution mode
npm start

```
