# 🎲 BET PLATFORM - Sports Betting Platform

Professional sports betting platform built with modern technologies, featuring real-time odds, live betting, and secure wallet management.

## ✨ Features

### 🎯 Core Features
- ✅ **Landing Page** - Professional SaaS-style landing page
- ✅ **User Authentication** - Secure registration & login with JWT
- ✅ **Live Betting** - Real-time odds and match updates via WebSocket
- ✅ **Wallet System** - Deposit & withdrawal with transaction history
- ✅ **Bet Management** - Place single bets and combo bets
- ✅ **Live Scoring** - Real-time match scores and status updates
- ✅ **Admin Panel** - Dashboard for managing matches, users, bets (coming soon)

### 🎨 UI/UX Features
- 🎯 **Responsive Design** - Mobile-first, 100% responsive
- 🌙 **Dark Mode** - Toggle between light and dark themes
- ⚡ **Smooth Animations** - Fade, slide transitions
- 📊 **Loading Skeletons** - Better perceived performance
- 💳 **Sticky Bet Slip** - Persistent bet tracking
- 🎤 **Toast Notifications** - Real-time feedback (coming soon)
- ♿ **Accessibility** - WCAG compliance

### 🔐 Security Features
- 🔒 **Password Hashing** - bcryptjs encryption
- 🎫 **JWT Tokens** - Access + Refresh token system
- 🛡️ **CORS Protection** - Cross-origin security
- 🔍 **Input Validation** - XSS & SQL injection prevention
- 💰 **Balance Locking** - Prevent race conditions during bets

## 🛠️ Tech Stack

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Modern styling (Grid, Flexbox, custom properties)
- **Vanilla JavaScript** - No frameworks, pure JS
- **Socket.io Client** - Real-time WebSocket communication

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **Socket.io** - Real-time bidirectional communication
- **JWT** - Token-based authentication
- **bcryptjs** - Password hashing
- **Express Validator** - Input validation

### Database (Ready for Integration)
- **MySQL** - Relational database
- **MongoDB** - NoSQL option

## 📁 Project Structure

```
bet-platform/
├── frontend/
│   ├── index.html                 # Landing page
│   ├── pages/
│   │   └── home.html              # Betting dashboard
│   ├── assets/
│   │   ├── css/
│   │   │   ├── style.css          # Global styles
│   │   │   ├── landing.css        # Landing page styles
│   │   │   └── home.css           # Home page styles
│   │   ├── js/
│   │   │   ├── main.js            # Landing page script
│   │   │   └── home.js            # Home page script
│   │   └── images/                # Logo assets
│   └── package.json               # Frontend dependencies
│
└── backend/
    ├── src/
    │   ├── server.js              # Express server setup
    │   ├── config/
    │   │   └── database.js        # DB connection config
    │   ├── models/
    │   │   ├── matches.js         # Match data model
    │   │   ├── bets.js            # Bet management
    │   │   └── wallet.js          # Wallet operations
    │   ├── routes/
    │   │   ├── auth.js            # Auth endpoints
    │   │   ├── matches.js         # Match endpoints
    │   │   ├── bets.js            # Bet endpoints
    │   │   └── wallet.js          # Wallet endpoints
    │   ├── middleware/
    │   │   ├── auth.js            # JWT verification
    │   │   └── validation.js      # Input validation
    │   ├── utils/
    │   │   └── security.js        # Security utilities
    │   └── services/              # Business logic
    ├── .env                       # Environment variables
    └── package.json               # Backend dependencies
```

## 🚀 Getting Started

### Prerequisites
- Node.js 14+
- npm or yarn

### Installation

**1. Backend Setup**
```bash
cd bet-platform/backend
npm install
```

**2. Configure Environment**
```bash
# Create .env file (already provided)
# Update with your settings
```

**3. Start Backend Server**
```bash
npm run dev
```
Server runs on `http://localhost:3000`

**4. Frontend Setup**
```bash
cd frontend
npm install
```

**5. Start Frontend Server**
```bash
npm run dev
```
Frontend runs on `http://localhost:5000`

### Access the Application
- **Landing Page**: http://localhost:5000
- **Backend API**: http://localhost:3000/api
- **WebSocket**: ws://localhost:3000

## 📋 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/refresh` - Refresh token
- `GET /api/auth/me` - Get current user

### Matches
- `GET /api/matches` - Get all matches
- `GET /api/matches/:id` - Get single match
- `GET /api/matches/live/list` - Get live matches

### Bets
- `POST /api/bets/place` - Place new bet
- `GET /api/bets` - Get user bets
- `GET /api/bets/:id` - Get single bet

### Wallet
- `GET /api/wallet` - Get wallet info
- `GET /api/wallet/transactions/list` - Get transactions
- `POST /api/wallet/deposit` - Deposit funds
- `POST /api/wallet/withdraw` - Request withdrawal

## 🎨 Design System

### Colors
```css
Primary: #0f172a (Deep Navy)
Secondary: #1e293b (Slate)
Accent: #2563eb (Bright Blue)
Success: #10b981 (Green)
Danger: #ef4444 (Red)
Background: #ffffff (White)
```

### Typography
- **Font Family**: Inter, Poppins
- **Headings**: Poppins (700)
- **Body**: Inter (400-600)

### Spacing
- Base unit: 0.5rem
- Scales: 0.5rem, 1rem, 1.5rem, 2rem, 3rem

## 📱 Responsive Breakpoints
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## 🔐 Security Implementation

### Password Security
```javascript
const hashedPassword = await hashPassword(password); // bcrypt with salt 10
```

### JWT Authentication
```javascript
const token = generateToken({ id, email, role }); // HS256
```

### Input Validation
- Express Validator rules applied
- XSS sanitization on inputs
- SQL injection prevention through parameterization

### Rate Limiting
- Implement on deploy
- Prevent brute force attacks
- Throttle API requests

## 🧪 Testing

Run tests (when available):
```bash
npm test
```

## 📈 Future Enhancements

- [ ] Database integration (MySQL/MongoDB)
- [ ] Admin panel with full functionality
- [ ] Casino games module
- [ ] Affiliate system
- [ ] Mobile app (React Native)
- [ ] Advanced analytics dashboard
- [ ] Push notifications
- [ ] Payment gateway integration (Stripe, etc.)
- [ ] SMS verification
- [ ] Cryptocurrency support

## 🐛 Known Issues
- Mock data currently used (replace with real database)
- Admin endpoints not yet implemented
- Casino games not available
- Real payment processing not integrated

## 📝 Environment Variables

```env
NODE_ENV=development
PORT=3000
JWT_SECRET=your_jwt_secret_key
JWT_REFRESH_SECRET=your_jwt_refresh_secret_key
DB_TYPE=mysql
DB_HOST=localhost
DB_PORT=3306
DB_NAME=bet_platform
DB_USER=root
DB_PASSWORD=
CORS_ORIGIN=http://localhost:5000
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:
1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Push to branch
5. Create Pull Request

## 📄 License

ISC

## 🆘 Support

For issues and questions:
- Create an issue on GitHub
- Email: support@betplatform.com

## 👨‍💻 Authors

Developed with ❤️ for professional sports betting.

---

**Last Updated**: January 31, 2026

⭐ If you find this project useful, please star it!
