# URL Shortener and QR Code Generator API Documentation

## Overview
RESTful API for URL shortening with analytics and QR code generation, built with Node.js, Express, and MySQL.

## Base URL
```
http://localhost:3000/api/v1
```

## Database Schema

### Users Table
```sql
CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### URLs Table
```sql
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
```

### URL Analytics Table
```sql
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

---

## Authentication APIs

### 1. Register User
**POST** `/auth/register`

**Request Body:**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePass123!"
}
```

**Response (201):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```

---

### 2. Login User
**POST** `/auth/login`

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "SecurePass123!"
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 1,
      "username": "john_doe",
      "email": "john@example.com"
    }
  }
}
```

---

### 3. Logout User
**POST** `/auth/logout`

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200):**
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

---

## URL Shortening APIs

### 4. Shorten URL
**POST** `/urls/shorten`

**Headers (Optional for authenticated users):**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "original_url": "https://www.example.com/very/long/url/with/many/parameters?id=123",
  "custom_alias": "mylink",
  "title": "Example Website",
  "description": "My favorite example site",
  "expires_at": "2024-12-31T23:59:59Z"
}
```

**Fields:**
- `original_url` (required): The URL to shorten
- `custom_alias` (optional): Custom short code (3-50 chars, alphanumeric and hyphens)
- `title` (optional): Title for the link
- `description` (optional): Description
- `expires_at` (optional): Expiration date in ISO format

**Response (201):**
```json
{
  "success": true,
  "message": "URL shortened successfully",
  "data": {
    "id": 1,
    "original_url": "https://www.example.com/very/long/url/with/many/parameters?id=123",
    "short_code": "abc123",
    "short_url": "http://localhost:3000/abc123",
    "custom_alias": "mylink",
    "alias_url": "http://localhost:3000/mylink",
    "qr_code_url": "http://localhost:3000/api/v1/urls/abc123/qr",
    "title": "Example Website",
    "description": "My favorite example site",
    "expires_at": "2024-12-31T23:59:59.000Z",
    "created_at": "2024-01-15T10:30:00.000Z"
  }
}
```

---

### 5. Get URL Details
**GET** `/urls/:shortCode`

**Headers (Required for private URLs):**
```
Authorization: Bearer <token>
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "original_url": "https://www.example.com/very/long/url/with/many/parameters?id=123",
    "short_code": "abc123",
    "short_url": "http://localhost:3000/abc123",
    "custom_alias": "mylink",
    "title": "Example Website",
    "description": "My favorite example site",
    "click_count": 42,
    "is_active": true,
    "expires_at": "2024-12-31T23:59:59.000Z",
    "created_at": "2024-01-15T10:30:00.000Z",
    "updated_at": "2024-01-15T10:30:00.000Z"
  }
}
```

---

### 6. Get User's URLs
**GET** `/urls`

**Headers:**
```
Authorization: Bearer <token>
```

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10)
- `search` (optional): Search in title and original URL
- `sort` (optional): Sort field (created_at, click_count) (default: created_at)
- `order` (optional): asc/desc (default: desc)

**Example:**
```
GET /urls?page=1&limit=10&sort=click_count&order=desc
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "urls": [
      {
        "id": 1,
        "original_url": "https://www.example.com/very/long/url",
        "short_code": "abc123",
        "short_url": "http://localhost:3000/abc123",
        "custom_alias": "mylink",
        "title": "Example Website",
        "click_count": 42,
        "is_active": true,
        "created_at": "2024-01-15T10:30:00.000Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 1,
      "totalPages": 1
    }
  }
}
```

---

### 7. Update URL
**PUT** `/urls/:shortCode`

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "title": "Updated Example Website",
  "description": "Updated description",
  "is_active": true
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "URL updated successfully",
  "data": {
    "id": 1,
    "title": "Updated Example Website",
    "description": "Updated description",
    "is_active": true,
    "updated_at": "2024-01-15T11:00:00.000Z"
  }
}
```

---

### 8. Delete URL
**DELETE** `/urls/:shortCode`

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200):**
```json
{
  "success": true,
  "message": "URL deleted successfully"
}
```

---

### 9. Toggle URL Active Status
**PATCH** `/urls/:shortCode/toggle`

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "is_active": false
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "URL status updated",
  "data": {
    "id": 1,
    "is_active": false
  }
}
```

---

## QR Code APIs

### 10. Generate QR Code
**GET** `/urls/:shortCode/qr`

**Query Parameters:**
- `size` (optional): QR code size in pixels (default: 300, min: 100, max: 1000)
- `format` (optional): png/svg (default: png)
- `color` (optional): Foreground color in hex (default: 000000)
- `bgcolor` (optional): Background color in hex (default: ffffff)

**Example:**
```
GET /urls/abc123/qr?size=500&format=png&color=1a73e8&bgcolor=ffffff
```

**Response (200):**
- Content-Type: `image/png` or `image/svg+xml`
- Returns the QR code image

---

### 11. Download QR Code
**GET** `/urls/:shortCode/qr/download`

**Query Parameters:**
- Same as Generate QR Code

**Response (200):**
- Content-Type: `image/png` or `image/svg+xml`
- Content-Disposition: `attachment; filename="qr-code-abc123.png"`
- Returns the QR code image for download

---

## Analytics APIs

### 12. Get URL Analytics
**GET** `/urls/:shortCode/analytics`

**Headers:**
```
Authorization: Bearer <token>
```

**Query Parameters:**
- `start_date` (optional): Start date in ISO format
- `end_date` (optional): End date in ISO format
- `group_by` (optional): day/week/month (default: day)

**Example:**
```
GET /urls/abc123/analytics?start_date=2024-01-01&end_date=2024-01-31&group_by=day
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "total_clicks": 42,
    "unique_ips": 28,
    "clicks_by_date": [
      { "date": "2024-01-15", "clicks": 15 },
      { "date": "2024-01-16", "clicks": 27 }
    ],
    "top_countries": [
      { "country": "United States", "clicks": 20 },
      { "country": "India", "clicks": 12 },
      { "country": "United Kingdom", "clicks": 10 }
    ],
    "top_cities": [
      { "city": "New York", "clicks": 10 },
      { "city": "Mumbai", "clicks": 8 },
      { "city": "London", "clicks": 7 }
    ],
    "devices": [
      { "device_type": "desktop", "clicks": 25 },
      { "device_type": "mobile", "clicks": 15 },
      { "device_type": "tablet", "clicks": 2 }
    ],
    "browsers": [
      { "browser": "Chrome", "clicks": 30 },
      { "browser": "Firefox", "clicks": 8 },
      { "browser": "Safari", "clicks": 4 }
    ],
    "operating_systems": [
      { "os": "Windows", "clicks": 20 },
      { "os": "Android", "clicks": 12 },
      { "os": "macOS", "clicks": 10 }
    ],
    "top_referrers": [
      { "referer": "https://google.com", "clicks": 15 },
      { "referer": "https://twitter.com", "clicks": 10 },
      { "referer": "direct", "clicks": 17 }
    ]
  }
}
```

---

### 13. Get Dashboard Statistics
**GET** `/analytics/dashboard`

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "total_urls": 25,
    "total_clicks": 1250,
    "active_urls": 23,
    "expired_urls": 2,
    "clicks_today": 48,
    "clicks_this_week": 320,
    "clicks_this_month": 1250,
    "top_performing_urls": [
      {
        "short_code": "abc123",
        "title": "Example Website",
        "click_count": 150,
        "short_url": "http://localhost:3000/abc123"
      }
    ],
    "recent_clicks": [
      {
        "short_code": "abc123",
        "clicked_at": "2024-01-15T10:30:00.000Z",
        "country": "United States",
        "device_type": "desktop"
      }
    ]
  }
}
```

---

## Redirect API

### 14. Redirect to Original URL
**GET** `/:shortCode`

**Description:** Redirects to the original URL and tracks analytics

**Response (302):**
- Redirects to the original URL
- If URL is inactive or expired: Returns 410 Gone

```json
{
  "success": false,
  "error": "Gone",
  "message": "This short URL has expired or is no longer active"
}
```

**Response (404):**
```json
{
  "success": false,
  "error": "Not found",
  "message": "Short URL not found"
}
```

---

## Error Responses

### 400 Bad Request
```json
{
  "success": false,
  "error": "Validation error",
  "details": {
    "original_url": "Invalid URL format",
    "custom_alias": "Alias already exists"
  }
}
```

### 401 Unauthorized
```json
{
  "success": false,
  "error": "Unauthorized",
  "message": "Authentication required"
}
```

### 403 Forbidden
```json
{
  "success": false,
  "error": "Forbidden",
  "message": "You don't have permission to access this resource"
}
```

### 404 Not Found
```json
{
  "success": false,
  "error": "Not found",
  "message": "Short URL not found"
}
```

### 410 Gone
```json
{
  "success": false,
  "error": "Gone",
  "message": "This short URL has expired or is no longer active"
}
```

### 500 Internal Server Error
```json
{
  "success": false,
  "error": "Internal server error",
  "message": "An unexpected error occurred"
}
```

---

## Implementation Notes

### URL Shortening Algorithm
- Generate random 6-8 character alphanumeric codes
- Check for uniqueness before saving
- Support custom aliases with validation
- Validate original URL format

### QR Code Generation
- Use `qrcode` npm package
- Support PNG and SVG formats
- Allow customization of size and colors
- Cache generated QR codes for performance

### Analytics Tracking
- Track clicks asynchronously to avoid slowing redirects
- Use IP-based geolocation (geoip-lite package)
- Parse User-Agent for device/browser/OS info (ua-parser-js package)
- Store referer information
- Respect Do Not Track headers

### Authentication
- JWT tokens for authenticated users
- Anonymous URL creation allowed
- Authenticated users can manage their URLs
- Token expiry: 24 hours

### Security
- Rate limiting on URL creation (10 per hour for anonymous, 100 for authenticated)
- Validate and sanitize URLs to prevent malicious redirects
- Block shortened URLs that point to your own domain
- Implement CAPTCHA for anonymous users (optional)
- Check URLs against safe browsing APIs (optional)

### Performance
- Index on short_code for fast lookups
- Cache frequently accessed URLs in Redis (optional)
- Implement CDN for QR code images
- Use connection pooling for MySQL

### Environment Variables
```
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=url_shortener_db
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=24h
BASE_URL=http://localhost:3000
NODE_ENV=development
REDIS_HOST=localhost
REDIS_PORT=6379
```

### Dependencies
```json
{
  "express": "^4.18.2",
  "mysql2": "^3.6.0",
  "bcryptjs": "^2.4.3",
  "jsonwebtoken": "^9.0.2",
  "express-validator": "^7.0.1",
  "dotenv": "^16.3.1",
  "cors": "^2.8.5",
  "helmet": "^7.1.0",
  "express-rate-limit": "^7.1.5",
  "qrcode": "^1.5.3",
  "nanoid": "^3.3.7",
  "geoip-lite": "^1.4.7",
  "ua-parser-js": "^1.0.37",
  "redis": "^4.6.11"
}
```

### URL Code Generation
```javascript
// Example using nanoid
const { customAlphabet } = require('nanoid');
const nanoid = customAlphabet('0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz', 7);

const shortCode = nanoid(); // Generates 7-character code
```

### Testing
- Use Jest for unit tests
- Use Supertest for API endpoint tests
- Test redirect functionality
- Test QR code generation
- Test analytics tracking
- Aim for 80%+ code coverage
