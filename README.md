# Node.js + MySQL API Development - Internship Projects

Welcome! This workspace contains two complete API projects for learning Node.js and MySQL development.

---

## 📦 What's Included

### **Project 1: Notes Management & Bookmark Manager**
Personal productivity API for managing notes and bookmarks with tagging, search, and organization features.

**Key Features:**
- ✅ User authentication (JWT)
- ✅ Notes CRUD with tags and archiving
- ✅ Bookmarks CRUD with categories and favorites
- ✅ Search and filtering
- ✅ Pagination

### **Project 2: URL Shortener and QR Code Generator**
Professional URL shortening service with analytics, QR code generation, and custom aliases.

**Key Features:**
- ✅ URL shortening with custom aliases
- ✅ QR code generation (PNG/SVG)
- ✅ Comprehensive analytics (geolocation, devices, browsers)
- ✅ Click tracking and statistics
- ✅ Dashboard with insights
- ✅ Anonymous and authenticated usage

---

## 🚀 Quick Start

**Choose your starting point:**

### Option 1: Start with Notes Manager (Recommended for Beginners)
```bash
cd notes-bookmark-manager
cat README.md
```

### Option 2: Start with URL Shortener (Intermediate)
```bash
cd url-shortener-qr
cat README.md
```

### Option 3: Follow the Quick Start Guide
See `QUICK_START.md` for a 5-minute setup guide for both projects.

---

## 📂 Project Structure

```
internship/
├── README.md                           ← You are here!
├── PROJECT_STRUCTURE.md                ← Detailed overview of both projects
├── QUICK_START.md                      ← 5-minute setup guide
│
├── notes-bookmark-manager/
│   ├── README.md                       ← Project-specific guide
│   ├── package.json                    ← Dependencies
│   ├── .env.example                    ← Environment template
│   ├── docs/
│   │   ├── API_DOCUMENTATION.md        ← Complete API reference
│   │   └── IMPLEMENTATION_GUIDE.md     ← Step-by-step coding guide
│   ├── src/                            ← Source code directory
│   │   ├── config/                     ← Database configuration
│   │   ├── controllers/                ← Route handlers
│   │   ├── models/                     ← Database models
│   │   ├── routes/                     ← API routes
│   │   ├── middleware/                 ← Auth, validation, errors
│   │   ├── utils/                      ← Helper functions
│   │   └── server.js                   ← Entry point
│   └── tests/                          ← Test files
│
└── url-shortener-qr/
    ├── README.md                       ← Project-specific guide
    ├── package.json                    ← Dependencies
    ├── .env.example                    ← Environment template
    ├── docs/
    │   ├── API_DOCUMENTATION.md        ← Complete API reference
    │   └── IMPLEMENTATION_GUIDE.md     ← Step-by-step coding guide
    ├── src/                            ← Source code directory
    │   ├── config/                     ← Database & Redis config
    │   ├── controllers/                ← Route handlers
    │   ├── models/                     ← Database models
    │   ├── routes/                     ← API routes
    │   ├── middleware/                 ← Auth, validation, rate limiting
    │   ├── utils/                      ← QR, analytics, helpers
    │   └── server.js                   ← Entry point
    ├── public/
    │   └── qr-codes/                   ← Generated QR codes
    └── tests/                          ← Test files
```

---

## 📚 Documentation

### Main Guides (Start Here)
1. **PROJECT_STRUCTURE.md** - Complete overview of both projects
2. **QUICK_START.md** - Fast setup for both projects (5 minutes)

### Project-Specific Documentation
Each project contains:
- **README.md** - Setup, features, and getting started
- **docs/API_DOCUMENTATION.md** - All endpoints with examples
- **docs/IMPLEMENTATION_GUIDE.md** - Code implementation walkthrough

---

## 🎯 Learning Path

### Beginner Track
1. Read `PROJECT_STRUCTURE.md`
2. Start with `notes-bookmark-manager/`
3. Follow `notes-bookmark-manager/docs/IMPLEMENTATION_GUIDE.md`
4. Build the Notes API step by step
5. Test using examples from API documentation

### Intermediate Track
1. Complete the Notes Manager project first
2. Move to `url-shortener-qr/`
3. Follow `url-shortener-qr/docs/IMPLEMENTATION_GUIDE.md`
4. Implement URL shortening and analytics
5. Add QR code generation

### Topics You'll Learn
- ✅ RESTful API design principles
- ✅ Express.js framework
- ✅ MySQL database design and queries
- ✅ User authentication with JWT
- ✅ Password hashing with bcrypt
- ✅ Input validation and sanitization
- ✅ Error handling and middleware
- ✅ Security best practices
- ✅ Rate limiting
- ✅ Testing with Jest
- ✅ File generation and storage
- ✅ Analytics and tracking
- ✅ Geolocation and user agent parsing

---

## 🛠️ Prerequisites

Before starting, ensure you have:

```bash
# Node.js v16 or higher
node --version

# npm (comes with Node.js)
npm --version

# MySQL v8 or higher
mysql --version

# (Optional) Redis for caching
redis-server --version
```

### Installation Links
- **Node.js**: https://nodejs.org/
- **MySQL**: https://dev.mysql.com/downloads/
- **Redis** (optional): https://redis.io/download

---

## ⚡ Quick Setup Commands

### Notes & Bookmark Manager
```bash
cd notes-bookmark-manager
npm install
cp .env.example .env
# Edit .env with your database credentials
# Create database (see QUICK_START.md)
npm run dev
```

### URL Shortener & QR
```bash
cd url-shortener-qr
npm install
cp .env.example .env
mkdir -p public/qr-codes
# Edit .env with your database credentials
# Create database (see QUICK_START.md)
npm run dev
```

---

## 📖 API Endpoints Overview

### Notes & Bookmark Manager
- `POST /api/v1/auth/register` - Register user
- `POST /api/v1/auth/login` - Login user
- `GET/POST/PUT/DELETE /api/v1/notes` - Notes operations
- `GET/POST/PUT/DELETE /api/v1/bookmarks` - Bookmarks operations

### URL Shortener & QR
- `POST /api/v1/auth/register` - Register user
- `POST /api/v1/auth/login` - Login user
- `POST /api/v1/urls/shorten` - Shorten URL
- `GET /api/v1/urls/:shortCode/qr` - Get QR code
- `GET /api/v1/urls/:shortCode/analytics` - Get analytics
- `GET /:shortCode` - Redirect to original URL

**See individual API documentation for complete details.**

---

## 🧪 Testing

Both projects include Jest test setup:

```bash
# Run tests
npm test

# Run with coverage
npm run test:coverage

# Watch mode for development
npm run test:watch
```

---

## 🔒 Security Features

Both projects implement:
- JWT-based authentication
- Password hashing with bcrypt (10 rounds)
- SQL injection prevention (parameterized queries)
- Input validation and sanitization
- Rate limiting
- CORS configuration
- Security headers (Helmet)
- Environment-based configuration

---

## 🌟 Key Features Comparison

| Feature | Notes Manager | URL Shortener |
|---------|--------------|---------------|
| User Auth | ✅ | ✅ |
| CRUD Operations | ✅ | ✅ |
| Search & Filter | ✅ | ✅ |
| Pagination | ✅ | ✅ |
| Tagging | ✅ | ✅ (via categories) |
| Analytics | ❌ | ✅ |
| QR Codes | ❌ | ✅ |
| File Generation | ❌ | ✅ |
| Anonymous Access | ❌ | ✅ |
| Geolocation | ❌ | ✅ |
| Expiration | ❌ | ✅ |
| Caching | ❌ | ✅ (optional Redis) |

---

## 🎓 What You'll Build

### Project 1 Deliverables
- Complete authentication system
- Notes management with CRUD operations
- Bookmark management with categories
- Search and filtering functionality
- Comprehensive API with 15+ endpoints

### Project 2 Deliverables
- URL shortening service
- QR code generator
- Analytics tracking system
- Dashboard with statistics
- Redirect service with tracking
- Comprehensive API with 14+ endpoints

---

## 📝 Development Workflow

1. **Setup**: Follow QUICK_START.md
2. **Learn**: Read the API documentation
3. **Code**: Follow the implementation guide
4. **Test**: Test each endpoint as you build
5. **Verify**: Run the test suite
6. **Deploy**: Follow deployment checklist

---

## 🚀 Deployment Ready

Both projects include:
- Environment configuration templates
- Security best practices
- Error handling
- Logging structure
- Production optimization tips
- Deployment checklists

---

## 🤝 Getting Help

### Documentation Hierarchy
1. This README (overview)
2. PROJECT_STRUCTURE.md (detailed comparison)
3. QUICK_START.md (setup guide)
4. Project README files (project-specific)
5. API_DOCUMENTATION.md (endpoint reference)
6. IMPLEMENTATION_GUIDE.md (code walkthrough)

### Common Issues
See the "Troubleshooting" section in QUICK_START.md

---

## ✅ Implementation Checklist

### Notes Manager
- [ ] Project setup
- [ ] Database configuration
- [ ] User authentication
- [ ] Notes CRUD
- [ ] Bookmarks CRUD
- [ ] Search & filtering
- [ ] Testing
- [ ] Documentation review

### URL Shortener
- [ ] Project setup
- [ ] Database configuration
- [ ] URL shortening
- [ ] QR code generation
- [ ] Analytics tracking
- [ ] Dashboard statistics
- [ ] Testing
- [ ] Documentation review

---

## 🎯 Next Steps

1. **Choose a project** based on your skill level
2. **Read QUICK_START.md** for fast setup
3. **Follow the IMPLEMENTATION_GUIDE.md** in your chosen project
4. **Test your APIs** using the examples in API_DOCUMENTATION.md
5. **Build tests** for your implementations
6. **Deploy** (optional)

---

## 📦 Technologies Used

### Both Projects
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MySQL** - Database
- **JWT** - Authentication
- **bcryptjs** - Password hashing
- **express-validator** - Input validation
- **helmet** - Security headers
- **cors** - Cross-origin resource sharing
- **Jest** - Testing framework
- **Supertest** - API testing

### URL Shortener Additional
- **qrcode** - QR code generation
- **nanoid** - Short code generation
- **geoip-lite** - IP geolocation
- **ua-parser-js** - User agent parsing
- **redis** - Caching (optional)

---

## 📄 License

MIT License - Both projects are free to use for learning and development.

---

## 🎉 Ready to Start?

**Recommended Path:**
1. Open `QUICK_START.md`
2. Set up your first project (5 minutes)
3. Test the basic endpoints
4. Follow the implementation guide
5. Build amazing APIs!

Happy coding! 🚀

---

**Questions?** Check the documentation in each project's `docs/` folder!
