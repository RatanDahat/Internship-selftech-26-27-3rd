# Node.js + MySQL API Development Projects

This directory contains two separate API projects for learning and development.

---

## Project 1: Notes Management & Bookmark Manager

**Location**: `notes-bookmark-manager/`

### Overview
A RESTful API for managing personal notes and bookmarks with user authentication, tagging, search, and categorization features.

### Key Features
- User authentication (register, login, JWT)
- Notes CRUD with tagging and archiving
- Bookmarks CRUD with favorites and categories
- Search and filtering
- Pagination support

### Folder Structure
```
notes-bookmark-manager/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── notesController.js
│   │   └── bookmarksController.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Note.js
│   │   └── Bookmark.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── notesRoutes.js
│   │   └── bookmarksRoutes.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   ├── validators.js
│   │   └── errorHandler.js
│   ├── utils/
│   │   ├── jwt.js
│   │   └── responseHelper.js
│   └── server.js
├── tests/
│   ├── auth.test.js
│   ├── notes.test.js
│   └── bookmarks.test.js
├── docs/
│   ├── API_DOCUMENTATION.md
│   └── IMPLEMENTATION_GUIDE.md
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

### API Endpoints
- **Auth**: `/api/v1/auth/register`, `/api/v1/auth/login`, `/api/v1/auth/logout`
- **Notes**: `/api/v1/notes` (GET, POST, PUT, PATCH, DELETE)
- **Bookmarks**: `/api/v1/bookmarks` (GET, POST, PUT, PATCH, DELETE)

### Technologies
- Node.js, Express
- MySQL (mysql2)
- JWT, bcryptjs
- express-validator
- helmet, cors

---

## Project 2: URL Shortener and QR Code Generator

**Location**: `url-shortener-qr/`

### Overview
A powerful URL shortening service with QR code generation, comprehensive analytics tracking, and custom aliases.

### Key Features
- URL shortening with custom aliases
- Automatic QR code generation (PNG/SVG)
- Comprehensive analytics (clicks, geolocation, devices, browsers)
- Anonymous and authenticated URL creation
- Expiration support for temporary links
- Active/inactive URL toggling
- Dashboard statistics

### Folder Structure
```
url-shortener-qr/
├── src/
│   ├── config/
│   │   ├── database.js
│   │   └── redis.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── urlController.js
│   │   ├── qrController.js
│   │   └── analyticsController.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Url.js
│   │   └── Analytics.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── urlRoutes.js
│   │   ├── qrRoutes.js
│   │   ├── analyticsRoutes.js
│   │   └── redirectRoutes.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   ├── validators.js
│   │   ├── rateLimiter.js
│   │   └── errorHandler.js
│   ├── utils/
│   │   ├── jwt.js
│   │   ├── codeGenerator.js
│   │   ├── qrGenerator.js
│   │   ├── analyticsTracker.js
│   │   └── responseHelper.js
│   └── server.js
├── tests/
│   ├── auth.test.js
│   ├── url.test.js
│   ├── qr.test.js
│   └── analytics.test.js
├── docs/
│   ├── API_DOCUMENTATION.md
│   └── IMPLEMENTATION_GUIDE.md
├── public/
│   └── qr-codes/
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

### API Endpoints
- **Auth**: `/api/v1/auth/register`, `/api/v1/auth/login`
- **URLs**: `/api/v1/urls/shorten` (POST), `/api/v1/urls` (GET, PUT, DELETE)
- **QR Codes**: `/api/v1/urls/:shortCode/qr` (GET, download)
- **Analytics**: `/api/v1/urls/:shortCode/analytics`, `/api/v1/analytics/dashboard`
- **Redirect**: `/:shortCode` (GET - redirects and tracks)

### Technologies
- Node.js, Express
- MySQL (mysql2)
- JWT, bcryptjs
- qrcode (QR generation)
- nanoid (short code generation)
- geoip-lite (geolocation)
- ua-parser-js (user agent parsing)
- Redis (optional caching)

---

## Common Features

Both projects include:

✅ User authentication with JWT
✅ Secure password hashing with bcrypt
✅ Request validation with express-validator
✅ Rate limiting
✅ CORS and security headers (helmet)
✅ Comprehensive error handling
✅ Pagination support
✅ Search and filtering
✅ Complete API documentation
✅ Implementation guides
✅ Testing setup (Jest + Supertest)
✅ Environment-based configuration

---

## Getting Started

### Prerequisites
- Node.js (v16+)
- MySQL (v8+)
- npm or yarn
- Redis (optional for URL Shortener project)

### Quick Start for Each Project

**Notes & Bookmark Manager:**
```bash
cd notes-bookmark-manager
npm install
cp .env.example .env
# Configure .env with database credentials
# Create database and run schema from docs/API_DOCUMENTATION.md
npm run dev
```

**URL Shortener & QR:**
```bash
cd url-shortener-qr
npm install
cp .env.example .env
mkdir -p public/qr-codes
# Configure .env with database credentials
# Create database and run schema from docs/API_DOCUMENTATION.md
npm run dev
```

---

## Documentation

Each project contains:

1. **README.md** - Project overview, setup instructions, features
2. **docs/API_DOCUMENTATION.md** - Complete API reference with:
   - All endpoints
   - Request/response examples
   - Database schemas
   - Error responses
   - Authentication details

3. **docs/IMPLEMENTATION_GUIDE.md** - Step-by-step implementation with:
   - Code examples for each component
   - Best practices
   - Common issues and solutions
   - Testing guidelines
   - Deployment checklist

---

## Learning Path Recommendation

### Beginner
Start with **Notes & Bookmark Manager** as it covers fundamental concepts:
- Basic CRUD operations
- User authentication
- Database relationships
- Request validation

### Intermediate
Move to **URL Shortener & QR** to learn:
- Advanced analytics tracking
- File generation (QR codes)
- Complex queries and aggregations
- Caching strategies
- Background processing
- Geolocation and user agent parsing

---

## Database Setup

### Notes & Bookmark Manager Database
```sql
CREATE DATABASE notes_bookmarks_db;
USE notes_bookmarks_db;
-- Run schemas from docs/API_DOCUMENTATION.md
```

### URL Shortener Database
```sql
CREATE DATABASE url_shortener_db;
USE url_shortener_db;
-- Run schemas from docs/API_DOCUMENTATION.md
```

---

## Testing

Both projects use Jest and Supertest for testing:

```bash
# Run tests
npm test

# Run with coverage
npm run test:coverage

# Watch mode
npm run test:watch
```

---

## Development

Both projects support hot-reloading with nodemon:

```bash
npm run dev
```

---

## Production Deployment Checklist

- [ ] Set NODE_ENV=production
- [ ] Use strong JWT secrets
- [ ] Enable HTTPS/SSL
- [ ] Configure proper CORS origins
- [ ] Set up database backups
- [ ] Configure logging
- [ ] Set up monitoring
- [ ] Review rate limits
- [ ] Enable Redis caching (URL Shortener)
- [ ] Set up CDN for static files
- [ ] Configure reverse proxy (nginx)
- [ ] Set up CI/CD pipeline

---

## Support & Resources

- Complete API documentation in each project's `docs/` folder
- Implementation guides with code examples
- Test examples for reference
- Environment variable templates

---

## License

Both projects are licensed under MIT License.

---

## Next Steps

1. Choose a project based on your skill level
2. Read the project's README.md
3. Set up the database using the schema
4. Configure environment variables
5. Follow the IMPLEMENTATION_GUIDE.md
6. Test the APIs using the examples in API_DOCUMENTATION.md
7. Write tests for your implementations
8. Deploy to your chosen platform

Happy coding! 🚀
