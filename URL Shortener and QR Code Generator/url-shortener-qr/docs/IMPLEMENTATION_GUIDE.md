# URL Shortener & QR Code Generator - Implementation Guide

## Step-by-Step Implementation

### Phase 1: Project Setup

#### 1.1 Initialize Project
```bash
cd url-shortener-qr
npm install
cp .env.example .env
mkdir -p public/qr-codes
```

#### 1.2 Database Setup
Create the MySQL database and tables using the schema in `API_DOCUMENTATION.md`.

---

### Phase 2: Database Configuration

#### 2.1 Create `src/config/database.js`
```javascript
const mysql = require('mysql2/promise');
require('dotenv').config();

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0
});

module.exports = pool;
```

#### 2.2 Create `src/config/redis.js` (Optional)
```javascript
const redis = require('redis');

let redisClient = null;

if (process.env.REDIS_ENABLED === 'true') {
  redisClient = redis.createClient({
    host: process.env.REDIS_HOST,
    port: process.env.REDIS_PORT,
    password: process.env.REDIS_PASSWORD
  });

  redisClient.on('error', (err) => console.error('Redis error:', err));
  redisClient.connect();
}

module.exports = redisClient;
```

---

### Phase 3: Utilities

#### 3.1 Create `src/utils/codeGenerator.js`
```javascript
const { customAlphabet } = require('nanoid');

const nanoid = customAlphabet(
  '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz',
  parseInt(process.env.SHORT_CODE_LENGTH) || 7
);

exports.generateShortCode = () => {
  return nanoid();
};

exports.validateCustomAlias = (alias) => {
  const regex = /^[a-zA-Z0-9-]{3,50}$/;
  return regex.test(alias);
};
```

#### 3.2 Create `src/utils/qrGenerator.js`
```javascript
const QRCode = require('qrcode');
const path = require('path');
const fs = require('fs').promises;

exports.generateQRCode = async (url, options = {}) => {
  const {
    size = 300,
    format = 'png',
    color = '000000',
    bgcolor = 'ffffff'
  } = options;

  const qrOptions = {
    width: size,
    color: {
      dark: `#${color}`,
      light: `#${bgcolor}`
    }
  };

  if (format === 'svg') {
    return await QRCode.toString(url, { ...qrOptions, type: 'svg' });
  } else {
    return await QRCode.toDataURL(url, qrOptions);
  }
};

exports.saveQRCode = async (url, shortCode, options = {}) => {
  const qrCodeDir = process.env.QR_CODE_DIR || 'public/qr-codes';
  const filename = `${shortCode}.png`;
  const filepath = path.join(qrCodeDir, filename);

  await QRCode.toFile(filepath, url, {
    width: options.size || 300,
    color: {
      dark: `#${options.color || '000000'}`,
      light: `#${options.bgcolor || 'ffffff'}`
    }
  });

  return filepath;
};
```

#### 3.3 Create `src/utils/analyticsTracker.js`
```javascript
const geoip = require('geoip-lite');
const UAParser = require('ua-parser-js');

exports.parseUserAgent = (userAgent) => {
  const parser = new UAParser(userAgent);
  const result = parser.getResult();
  
  return {
    browser: result.browser.name || 'Unknown',
    os: result.os.name || 'Unknown',
    device_type: result.device.type || 'desktop'
  };
};

exports.getGeolocation = (ip) => {
  const geo = geoip.lookup(ip);
  
  if (!geo) {
    return { country: 'Unknown', city: 'Unknown' };
  }
  
  return {
    country: geo.country || 'Unknown',
    city: geo.city || 'Unknown'
  };
};

exports.getClientIp = (req) => {
  return req.headers['x-forwarded-for']?.split(',')[0] ||
         req.headers['x-real-ip'] ||
         req.connection.remoteAddress ||
         req.socket.remoteAddress;
};
```

#### 3.4 Create `src/utils/jwt.js`
```javascript
const jwt = require('jsonwebtoken');

exports.generateToken = (userId) => {
  return jwt.sign(
    { id: userId },
    process.env.JWT_SECRET,
    { expiresIn: process.env.JWT_EXPIRE }
  );
};

exports.verifyToken = (token) => {
  return jwt.verify(token, process.env.JWT_SECRET);
};
```

#### 3.5 Create `src/utils/responseHelper.js`
```javascript
exports.successResponse = (res, statusCode, message, data = null) => {
  const response = { success: true, message };
  if (data) response.data = data;
  return res.status(statusCode).json(response);
};

exports.errorResponse = (res, statusCode, error, details = null) => {
  const response = { success: false, error };
  if (details) response.details = details;
  return res.status(statusCode).json(response);
};
```

---

### Phase 4: Middleware

#### 4.1 Create `src/middleware/authMiddleware.js`
```javascript
const { verifyToken } = require('../utils/jwt');
const { errorResponse } = require('../utils/responseHelper');

exports.authenticate = async (req, res, next) => {
  try {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
      return errorResponse(res, 401, 'Unauthorized', 'No token provided');
    }

    const decoded = verifyToken(token);
    req.userId = decoded.id;
    next();
  } catch (error) {
    return errorResponse(res, 401, 'Unauthorized', 'Invalid or expired token');
  }
};

exports.optionalAuth = async (req, res, next) => {
  try {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (token) {
      const decoded = verifyToken(token);
      req.userId = decoded.id;
    }
    
    next();
  } catch (error) {
    next();
  }
};
```

#### 4.2 Create `src/middleware/validators.js`
```javascript
const { body, query, validationResult } = require('express-validator');
const { errorResponse } = require('../utils/responseHelper');
const { validateCustomAlias } = require('../utils/codeGenerator');

exports.validateShortenURL = [
  body('original_url')
    .isURL({ protocols: ['http', 'https'] })
    .withMessage('Invalid URL format'),
  body('custom_alias')
    .optional()
    .custom(value => {
      if (!validateCustomAlias(value)) {
        throw new Error('Custom alias must be 3-50 alphanumeric characters or hyphens');
      }
      return true;
    }),
  body('title')
    .optional()
    .trim()
    .isLength({ max: 200 })
    .withMessage('Title max 200 characters'),
  body('expires_at')
    .optional()
    .isISO8601()
    .withMessage('Invalid date format'),
];

exports.validateUpdateURL = [
  body('title').optional().trim().isLength({ max: 200 }),
  body('description').optional().trim(),
  body('is_active').optional().isBoolean(),
];

exports.validateQRParams = [
  query('size')
    .optional()
    .isInt({ min: 100, max: 1000 })
    .withMessage('Size must be between 100 and 1000'),
  query('format')
    .optional()
    .isIn(['png', 'svg'])
    .withMessage('Format must be png or svg'),
  query('color')
    .optional()
    .matches(/^[0-9A-Fa-f]{6}$/)
    .withMessage('Color must be 6-digit hex code'),
  query('bgcolor')
    .optional()
    .matches(/^[0-9A-Fa-f]{6}$/)
    .withMessage('Background color must be 6-digit hex code'),
];

exports.handleValidationErrors = (req, res, next) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
    const formattedErrors = {};
    errors.array().forEach(err => {
      formattedErrors[err.path] = err.msg;
    });
    return errorResponse(res, 400, 'Validation error', formattedErrors);
  }
  next();
};
```

#### 4.3 Create `src/middleware/rateLimiter.js`
```javascript
const rateLimit = require('express-rate-limit');

exports.shortenLimiter = rateLimit({
  windowMs: parseInt(process.env.RATE_LIMIT_WINDOW_MS) || 3600000,
  max: (req) => {
    return req.userId 
      ? parseInt(process.env.RATE_LIMIT_MAX_AUTHENTICATED) || 100
      : parseInt(process.env.RATE_LIMIT_MAX_ANONYMOUS) || 10;
  },
  message: {
    success: false,
    error: 'Too many requests',
    message: 'Rate limit exceeded. Please try again later.'
  }
});
```

---

### Phase 5: Models

#### 5.1 Create `src/models/User.js`
```javascript
const pool = require('../config/database');
const bcrypt = require('bcryptjs');

class User {
  static async create(username, email, password) {
    const hashedPassword = await bcrypt.hash(password, 10);
    const [result] = await pool.execute(
      'INSERT INTO users (username, email, password_hash) VALUES (?, ?, ?)',
      [username, email, hashedPassword]
    );
    return result.insertId;
  }

  static async findByEmail(email) {
    const [rows] = await pool.execute(
      'SELECT * FROM users WHERE email = ?',
      [email]
    );
    return rows[0];
  }

  static async findById(id) {
    const [rows] = await pool.execute(
      'SELECT id, username, email, created_at FROM users WHERE id = ?',
      [id]
    );
    return rows[0];
  }

  static async comparePassword(password, hashedPassword) {
    return bcrypt.compare(password, hashedPassword);
  }
}

module.exports = User;
```

#### 5.2 Create `src/models/Url.js`
```javascript
const pool = require('../config/database');
const { generateShortCode } = require('../utils/codeGenerator');

class Url {
  static async create(originalUrl, userId = null, customAlias = null, title = null, description = null, expiresAt = null) {
    const shortCode = customAlias || generateShortCode();
    
    // Check if custom alias already exists
    if (customAlias) {
      const existing = await this.findByShortCode(customAlias);
      if (existing) {
        throw new Error('Custom alias already exists');
      }
    }
    
    const [result] = await pool.execute(
      `INSERT INTO urls (user_id, original_url, short_code, custom_alias, title, description, expires_at) 
       VALUES (?, ?, ?, ?, ?, ?, ?)`,
      [userId, originalUrl, shortCode, customAlias, title, description, expiresAt]
    );
    
    return { id: result.insertId, shortCode };
  }

  static async findByShortCode(shortCode) {
    const [rows] = await pool.execute(
      'SELECT * FROM urls WHERE short_code = ? OR custom_alias = ?',
      [shortCode, shortCode]
    );
    return rows[0];
  }

  static async findByUserId(userId, options = {}) {
    const { page = 1, limit = 10, search = '', sort = 'created_at', order = 'desc' } = options;
    const offset = (page - 1) * limit;
    
    let query = 'SELECT * FROM urls WHERE user_id = ?';
    let params = [userId];
    
    if (search) {
      query += ' AND (title LIKE ? OR original_url LIKE ?)';
      params.push(`%${search}%`, `%${search}%`);
    }
    
    query += ` ORDER BY ${sort} ${order} LIMIT ? OFFSET ?`;
    params.push(parseInt(limit), parseInt(offset));
    
    const [rows] = await pool.execute(query, params);
    
    const [countResult] = await pool.execute(
      'SELECT COUNT(*) as total FROM urls WHERE user_id = ?',
      [userId]
    );
    
    return {
      urls: rows,
      total: countResult[0].total
    };
  }

  static async update(id, userId, updates) {
    const { title, description, is_active } = updates;
    const [result] = await pool.execute(
      'UPDATE urls SET title = ?, description = ?, is_active = ? WHERE id = ? AND user_id = ?',
      [title, description, is_active, id, userId]
    );
    return result.affectedRows > 0;
  }

  static async incrementClickCount(id) {
    await pool.execute(
      'UPDATE urls SET click_count = click_count + 1 WHERE id = ?',
      [id]
    );
  }

  static async delete(id, userId) {
    const [result] = await pool.execute(
      'DELETE FROM urls WHERE id = ? AND user_id = ?',
      [id, userId]
    );
    return result.affectedRows > 0;
  }

  static async isExpired(url) {
    if (!url.expires_at) return false;
    return new Date(url.expires_at) < new Date();
  }
}

module.exports = Url;
```

#### 5.3 Create `src/models/Analytics.js`
```javascript
const pool = require('../config/database');

class Analytics {
  static async track(urlId, data) {
    const { ip_address, user_agent, referer, country, city, device_type, browser, os } = data;
    
    await pool.execute(
      `INSERT INTO url_analytics 
       (url_id, ip_address, user_agent, referer, country, city, device_type, browser, os) 
       VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)`,
      [urlId, ip_address, user_agent, referer, country, city, device_type, browser, os]
    );
  }

  static async getUrlAnalytics(urlId, startDate = null, endDate = null) {
    let dateFilter = '';
    let params = [urlId];
    
    if (startDate && endDate) {
      dateFilter = ' AND clicked_at BETWEEN ? AND ?';
      params.push(startDate, endDate);
    }
    
    // Total clicks
    const [totalClicks] = await pool.execute(
      `SELECT COUNT(*) as total FROM url_analytics WHERE url_id = ?${dateFilter}`,
      params
    );
    
    // Unique IPs
    const [uniqueIps] = await pool.execute(
      `SELECT COUNT(DISTINCT ip_address) as unique FROM url_analytics WHERE url_id = ?${dateFilter}`,
      params
    );
    
    // Clicks by date
    const [clicksByDate] = await pool.execute(
      `SELECT DATE(clicked_at) as date, COUNT(*) as clicks 
       FROM url_analytics WHERE url_id = ?${dateFilter}
       GROUP BY DATE(clicked_at) ORDER BY date`,
      params
    );
    
    // Top countries
    const [topCountries] = await pool.execute(
      `SELECT country, COUNT(*) as clicks FROM url_analytics 
       WHERE url_id = ?${dateFilter}
       GROUP BY country ORDER BY clicks DESC LIMIT 10`,
      params
    );
    
    // Top cities
    const [topCities] = await pool.execute(
      `SELECT city, COUNT(*) as clicks FROM url_analytics 
       WHERE url_id = ?${dateFilter}
       GROUP BY city ORDER BY clicks DESC LIMIT 10`,
      params
    );
    
    // Devices
    const [devices] = await pool.execute(
      `SELECT device_type, COUNT(*) as clicks FROM url_analytics 
       WHERE url_id = ?${dateFilter}
       GROUP BY device_type`,
      params
    );
    
    // Browsers
    const [browsers] = await pool.execute(
      `SELECT browser, COUNT(*) as clicks FROM url_analytics 
       WHERE url_id = ?${dateFilter}
       GROUP BY browser ORDER BY clicks DESC LIMIT 10`,
      params
    );
    
    // Operating Systems
    const [os] = await pool.execute(
      `SELECT os, COUNT(*) as clicks FROM url_analytics 
       WHERE url_id = ?${dateFilter}
       GROUP BY os ORDER BY clicks DESC LIMIT 10`,
      params
    );
    
    // Top referrers
    const [topReferrers] = await pool.execute(
      `SELECT COALESCE(referer, 'direct') as referer, COUNT(*) as clicks 
       FROM url_analytics WHERE url_id = ?${dateFilter}
       GROUP BY referer ORDER BY clicks DESC LIMIT 10`,
      params
    );
    
    return {
      total_clicks: totalClicks[0].total,
      unique_ips: uniqueIps[0].unique,
      clicks_by_date: clicksByDate,
      top_countries: topCountries,
      top_cities: topCities,
      devices,
      browsers,
      operating_systems: os,
      top_referrers: topReferrers
    };
  }

  static async getDashboardStats(userId) {
    const [totalUrls] = await pool.execute(
      'SELECT COUNT(*) as total FROM urls WHERE user_id = ?',
      [userId]
    );
    
    const [totalClicks] = await pool.execute(
      `SELECT SUM(click_count) as total FROM urls WHERE user_id = ?`,
      [userId]
    );
    
    const [activeUrls] = await pool.execute(
      'SELECT COUNT(*) as total FROM urls WHERE user_id = ? AND is_active = 1',
      [userId]
    );
    
    const [topUrls] = await pool.execute(
      `SELECT short_code, title, click_count FROM urls 
       WHERE user_id = ? ORDER BY click_count DESC LIMIT 5`,
      [userId]
    );
    
    return {
      total_urls: totalUrls[0].total,
      total_clicks: totalClicks[0].total || 0,
      active_urls: activeUrls[0].total,
      top_performing_urls: topUrls
    };
  }
}

module.exports = Analytics;
```

---

### Phase 6: Controllers

Create controllers for:
- `src/controllers/authController.js` - Register, login
- `src/controllers/urlController.js` - Shorten, retrieve, update, delete URLs
- `src/controllers/qrController.js` - Generate and download QR codes
- `src/controllers/analyticsController.js` - Analytics and dashboard stats
- `src/controllers/redirectController.js` - Handle redirects and track clicks

---

### Phase 7: Routes

Create route files connecting endpoints to controllers with middleware.

---

### Phase 8: Server Setup

#### 8.1 Create `src/server.js`
```javascript
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const path = require('path');
require('dotenv').config();

const authRoutes = require('./routes/authRoutes');
const urlRoutes = require('./routes/urlRoutes');
const analyticsRoutes = require('./routes/analyticsRoutes');
const redirectRoutes = require('./routes/redirectRoutes');
const { errorHandler } = require('./middleware/errorHandler');

const app = express();

// Middleware
app.use(helmet());
app.use(cors());
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use('/public', express.static(path.join(__dirname, '../public')));

// Routes
app.use('/api/v1/auth', authRoutes);
app.use('/api/v1/urls', urlRoutes);
app.use('/api/v1/analytics', analyticsRoutes);
app.use('/', redirectRoutes);

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'OK' });
});

// Error handler
app.use(errorHandler);

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
  console.log(`Base URL: ${process.env.BASE_URL}`);
});

module.exports = app;
```

---

### Phase 9: Testing

Create comprehensive tests for all endpoints and functionality.

---

### Phase 10: Deployment

Deploy with proper security, monitoring, and backup configurations.

---

## Implementation Checklist

- [ ] Project initialization
- [ ] Database configuration
- [ ] Redis configuration (optional)
- [ ] Short code generator
- [ ] QR code generator
- [ ] Analytics tracker
- [ ] JWT utilities
- [ ] Authentication middleware
- [ ] Validators
- [ ] Rate limiter
- [ ] User model
- [ ] URL model
- [ ] Analytics model
- [ ] All controllers
- [ ] All routes
- [ ] Server setup
- [ ] Public directory for QR codes
- [ ] Testing
- [ ] Documentation
- [ ] Security review
- [ ] Deployment

## Best Practices

1. **URL Validation**: Prevent malicious URLs and self-shortening
2. **Rate Limiting**: Different limits for anonymous vs authenticated users
3. **Analytics Privacy**: Respect Do Not Track headers
4. **QR Code Optimization**: Cache generated codes
5. **Database Indexing**: Optimize for fast lookups
6. **Error Handling**: Clear, secure error messages
7. **Security**: Sanitize inputs, use HTTPS in production

## Performance Tips

1. Use Redis for caching popular URLs
2. Generate QR codes asynchronously
3. Track analytics in background jobs
4. Implement database connection pooling
5. Use CDN for static QR code images
6. Add database indexes on frequently queried fields
