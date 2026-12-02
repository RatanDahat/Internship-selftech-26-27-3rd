# Quick Start Guide

## Overview

This workspace contains two Node.js + MySQL API projects:

1. **Notes Management & Bookmark Manager** - Personal notes and bookmark organization
2. **URL Shortener and QR Code Generator** - URL shortening with analytics and QR codes

---

## 🚀 Quick Setup (5 Minutes)

### Prerequisites Check
```bash
# Check Node.js (need v16+)
node --version

# Check MySQL (need v8+)
mysql --version

# Check npm
npm --version
```

---

## Project 1: Notes & Bookmark Manager

### 1. Navigate and Install
```bash
cd notes-bookmark-manager
npm install
```

### 2. Configure Environment
```bash
cp .env.example .env
```

Edit `.env`:
```env
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=notes_bookmarks_db
JWT_SECRET=your_random_secret_key_min_32_chars
```

### 3. Create Database
```bash
mysql -u root -p
```

```sql
CREATE DATABASE notes_bookmarks_db;
USE notes_bookmarks_db;

-- Users table
CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Notes table
CREATE TABLE notes (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT NOT NULL,
  title VARCHAR(200) NOT NULL,
  content TEXT,
  tags JSON,
  is_archived BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_user_id (user_id),
  INDEX idx_created_at (created_at)
);

-- Bookmarks table
CREATE TABLE bookmarks (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT NOT NULL,
  url VARCHAR(2048) NOT NULL,
  title VARCHAR(200),
  description TEXT,
  category VARCHAR(50),
  tags JSON,
  is_favorite BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_user_id (user_id),
  INDEX idx_category (category)
);
```

### 4. Start Server
```bash
npm run dev
```

### 5. Test API
```bash
# Register a user
curl -X POST http://localhost:3000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com",
    "password": "Password123"
  }'

# Login
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Password123"
  }'
```

---

## Project 2: URL Shortener & QR Code Generator

### 1. Navigate and Install
```bash
cd ../url-shortener-qr
npm install
```

### 2. Configure Environment
```bash
cp .env.example .env
mkdir -p public/qr-codes
```

Edit `.env`:
```env
PORT=3000
BASE_URL=http://localhost:3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=url_shortener_db
JWT_SECRET=your_random_secret_key_min_32_chars
```

### 3. Create Database
```bash
mysql -u root -p
```

```sql
CREATE DATABASE url_shortener_db;
USE url_shortener_db;

-- Users table
CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- URLs table
CREATE TABLE urls (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT,
  original_url VARCHAR(2048) NOT NULL,
  short_code VARCHAR(10) UNIQUE NOT NULL,
  custom_alias VARCHAR(50) UNIQUE,
  title VARCHAR(200),
  description TEXT,
  qr_code_path VARCHAR(255),
  click_count INT DEFAULT 0,
  is_active BOOLEAN DEFAULT TRUE,
  expires_at TIMESTAMP NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL,
  INDEX idx_short_code (short_code),
  INDEX idx_user_id (user_id),
  INDEX idx_custom_alias (custom_alias)
);

-- Analytics table
CREATE TABLE url_analytics (
  id INT PRIMARY KEY AUTO_INCREMENT,
  url_id INT NOT NULL,
  ip_address VARCHAR(45),
  user_agent TEXT,
  referer VARCHAR(2048),
  country VARCHAR(100),
  city VARCHAR(100),
  device_type VARCHAR(50),
  browser VARCHAR(50),
  os VARCHAR(50),
  clicked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (url_id) REFERENCES urls(id) ON DELETE CASCADE,
  INDEX idx_url_id (url_id),
  INDEX idx_clicked_at (clicked_at)
);
```

### 4. Start Server
```bash
npm run dev
```

### 5. Test API
```bash
# Shorten a URL (anonymous)
curl -X POST http://localhost:3000/api/v1/urls/shorten \
  -H "Content-Type: application/json" \
  -d '{
    "original_url": "https://www.example.com/very/long/url"
  }'

# Access the shortened URL
curl http://localhost:3000/abc123

# Get QR code
curl http://localhost:3000/api/v1/urls/abc123/qr?size=300
```

---

## 📚 Next Steps

### For Notes & Bookmark Manager:
1. Read `notes-bookmark-manager/docs/API_DOCUMENTATION.md` - All endpoints
2. Read `notes-bookmark-manager/docs/IMPLEMENTATION_GUIDE.md` - Code implementation
3. Test all endpoints using examples from documentation
4. Implement the controllers and routes following the guide

### For URL Shortener:
1. Read `url-shortener-qr/docs/API_DOCUMENTATION.md` - All endpoints
2. Read `url-shortener-qr/docs/IMPLEMENTATION_GUIDE.md` - Code implementation
3. Test URL shortening and QR generation
4. Explore analytics features

---

## 🔧 Troubleshooting

### Database Connection Error
```
Error: connect ECONNREFUSED
```
**Solution**: 
- Make sure MySQL is running: `mysql.server start` (Mac) or `net start MySQL80` (Windows)
- Check DB credentials in `.env`

### Port Already in Use
```
Error: listen EADDRINUSE :::3000
```
**Solution**: 
- Change PORT in `.env` to 3001 or another available port
- Or kill the process using port 3000

### JWT Token Error
```
Error: jwt must be provided
```
**Solution**: 
- Make sure to include `Authorization: Bearer <token>` header
- Get token from login response

### Module Not Found
```
Error: Cannot find module 'express'
```
**Solution**: 
```bash
npm install
```

---

## 📝 Common Commands

```bash
# Install dependencies
npm install

# Start development server (with auto-reload)
npm run dev

# Start production server
npm start

# Run tests
npm test

# Run tests with coverage
npm run test:coverage

# Check for security vulnerabilities
npm audit

# Fix vulnerabilities
npm audit fix
```

---

## 🎯 Testing with Postman

1. **Import Collection**: Create a Postman collection
2. **Set Base URL**: `http://localhost:3000/api/v1`
3. **Set Authorization**: After login, copy token and set as Bearer Token
4. **Test All Endpoints**: Follow the API documentation

---

## 🔐 Security Reminders

- ✅ Never commit `.env` files
- ✅ Use strong JWT secrets (min 32 characters)
- ✅ Use strong MySQL passwords
- ✅ Change default ports for production
- ✅ Enable HTTPS in production
- ✅ Review rate limits before deployment

---

## 📖 Documentation Structure

```
Each Project/
├── README.md                      ← Project overview & setup
├── docs/
│   ├── API_DOCUMENTATION.md      ← Complete API reference
│   └── IMPLEMENTATION_GUIDE.md   ← Step-by-step coding guide
└── ...
```

---

## 🎓 Learning Resources

### Topics Covered:
- RESTful API design
- JWT authentication
- MySQL database design
- Express.js middleware
- Input validation
- Error handling
- Rate limiting
- Security best practices
- Testing with Jest
- QR code generation
- Analytics tracking
- File storage

---

## ✅ Verification Checklist

**After Setup:**
- [ ] Node.js and npm installed
- [ ] MySQL installed and running
- [ ] Database created
- [ ] Tables created
- [ ] Dependencies installed (`node_modules/` exists)
- [ ] `.env` file configured
- [ ] Server starts without errors
- [ ] Can register a user
- [ ] Can login and get JWT token
- [ ] Can access protected endpoints with token

---

## 🚀 Ready to Code!

Both projects are now set up and ready for development. Follow the implementation guides in the `docs/` folder of each project to build out the complete APIs.

**Start with:** `notes-bookmark-manager/docs/IMPLEMENTATION_GUIDE.md`

**Questions?** Check the API documentation or implementation guides!

Happy Coding! 🎉
