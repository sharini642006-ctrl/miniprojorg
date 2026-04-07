# NagarSeva / நகர சேவை
Civic Problem Reporting App — Full Stack (Node.js + Vanilla HTML/CSS/JS)

---

## 📁 Folder Structure

```
nagarseva-vscode/
├── server.js              ← Express backend (all API routes)
├── package.json           ← Dependencies
├── README.md              ← This file
├── data/
│   ├── complaints.json    ← Complaint data (auto-created)
│   └── admins.json        ← Admin accounts (auto-created)
├── uploads/               ← Uploaded photos (auto-created)
└── public/
    ├── index.html         ← User app (login + report + history)
    ├── admin.html         ← Admin dashboard
    ├── css/
    │   └── style.css      ← All styles (bilingual, responsive)
    └── js/
        ├── app.js         ← User app JavaScript
        └── admin.js       ← Admin dashboard JavaScript
```

---

## 🚀 Steps to Run in VS Code

### 1. Install Node.js
Download from: https://nodejs.org (LTS version)

### 2. Open in VS Code
```bash
# Open the nagarseva-vscode folder in VS Code
# Open Terminal (Ctrl + `)
```

### 3. Install dependencies
```bash
npm install
```

### 4. Start the server
```bash
npm start
```
Or with auto-reload:
```bash
npm run dev
```

### 5. Open in browser
- **User App:** http://localhost:3000
- **Admin Dashboard:** http://localhost:3000/admin

---

## 🔑 Default Admin Credentials

| Field      | Value      |
|------------|------------|
| Admin ID   | `admin`    |
| Password   | `admin123` |

> These are created automatically on first run.

---

## 📋 API Endpoints

| Method | Endpoint                | Description           | Auth Required |
|--------|------------------------|-----------------------|---------------|
| GET    | /api/health            | Server health check   | No            |
| POST   | /api/complaint         | Submit complaint      | No            |
| GET    | /api/complaints        | List complaints       | No            |
| GET    | /api/complaints/stats  | Stats summary         | No            |
| PUT    | /api/status            | Update status         | Admin Token   |
| DELETE | /api/complaint/:id     | Delete complaint      | Admin Token   |
| POST   | /api/admin/login       | Admin login           | No            |
| POST   | /api/admin/register    | Register new admin    | Secret Key    |
| POST   | /api/admin/logout      | Admin logout          | Admin Token   |

---

## ➕ Register New Admin

Send a POST request to `/api/admin/register`:
```json
{
  "adminId": "youradmin",
  "password": "yourpassword",
  "secretKey": "nagarseva-admin-secret-2024"
}
```

---

## 🌐 Features

- ✅ Auto-login (name + mobile saved in localStorage, no re-login)
- ✅ Bilingual English + Tamil UI
- ✅ 4 problem types: Garbage, Water, Road, Light
- ✅ Leaflet map + OpenStreetMap (click to place, drag marker)
- ✅ Auto-detect current location (GPS)
- ✅ Reverse geocoding (Nominatim — free, no API key needed)
- ✅ Photo upload (file only, no camera permission needed)
- ✅ Optional voice recording
- ✅ JSON file storage (no MongoDB/database setup needed)
- ✅ Admin dashboard with map, filters, status update, delete

---

## 📝 Notes

- Data is stored in `data/complaints.json` — no database required
- Photos are saved in `uploads/` folder
- For production use, replace JSON storage with MongoDB/PostgreSQL
- Change port: set `PORT` environment variable (default: 3000)
