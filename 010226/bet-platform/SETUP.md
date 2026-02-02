# SETUP GUIDE - BET PLATFORM

## Quick Start (5 minutes)

### Step 1: Backend Setup
```bash
cd bet-platform/backend
npm install
npm run dev
```
✅ Backend running on `http://localhost:3000`

### Step 2: Frontend Setup (New Terminal)
```bash
cd bet-platform/frontend
npm install
npm run dev
```
✅ Frontend running on `http://localhost:5000`

### Step 3: Access Application
- Open browser: `http://localhost:5000`
- Click "Đăng ký ngay" to register
- Use test account:
  - Email: test@example.com
  - Password: password123

## 📋 Complete API Testing

### Test User Registration
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com",
    "password": "password123"
  }'
```

### Test User Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
```

Response includes `token` - use in Authorization header:
```
Authorization: Bearer <token>
```

### Get Matches
```bash
curl http://localhost:3000/api/matches
```

### Place Bet (Requires Auth)
```bash
curl -X POST http://localhost:3000/api/bets/place \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "matchId": 1,
    "odds": 2.10,
    "amount": 100000,
    "betType": "single"
  }'
```

### Get Wallet
```bash
curl -H "Authorization: Bearer <token>" \
  http://localhost:3000/api/wallet
```

### Deposit
```bash
curl -X POST http://localhost:3000/api/wallet/deposit \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "amount": 500000,
    "method": "bank"
  }'
```

## 🎨 Customize Brand

Edit these files to change branding:

### Logo & Colors
**File**: `frontend/assets/css/style.css`
```css
:root {
  --primary: #0f172a;      /* Change main color */
  --secondary: #1e293b;
  --accent: #2563eb;
}
```

### Company Name
**Landing**: `frontend/index.html` (search for "BET PLATFORM")
**Home**: `frontend/pages/home.html` (search for "BET PLATFORM")

### League Logos
**File**: `frontend/assets/images/` (add your logo files)
**Update**: `frontend/index.html` (line with league images)

## 🗄️ Database Integration (Future)

### MySQL Setup
```sql
CREATE DATABASE bet_platform;

CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  username VARCHAR(255) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  role ENUM('user', 'admin') DEFAULT 'user',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE matches (
  id INT PRIMARY KEY AUTO_INCREMENT,
  league VARCHAR(255),
  home_team VARCHAR(255),
  away_team VARCHAR(255),
  start_time DATETIME,
  status ENUM('scheduled', 'live', 'finished'),
  home_score INT,
  away_score INT,
  odds_home DECIMAL(10,2),
  odds_draw DECIMAL(10,2),
  odds_away DECIMAL(10,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE bets (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT NOT NULL,
  match_id INT NOT NULL,
  odds DECIMAL(10,2),
  amount DECIMAL(12,2),
  bet_type ENUM('single', 'combo'),
  status ENUM('active', 'won', 'lost', 'cancelled'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (match_id) REFERENCES matches(id)
);

CREATE TABLE wallets (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT UNIQUE NOT NULL,
  balance DECIMAL(12,2) DEFAULT 0,
  locked_balance DECIMAL(12,2) DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE transactions (
  id VARCHAR(100) PRIMARY KEY,
  user_id INT NOT NULL,
  type ENUM('deposit', 'withdraw', 'bet_place', 'bet_win'),
  amount DECIMAL(12,2),
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### Update Backend `.env`
```env
DB_TYPE=mysql
DB_HOST=localhost
DB_PORT=3306
DB_NAME=bet_platform
DB_USER=root
DB_PASSWORD=your_password
```

## 🚀 Deployment

### Backend (Heroku/Vercel)
```bash
git init
git add .
git commit -m "Initial commit"
heroku create your-app-name
git push heroku main
```

### Frontend (Netlify/GitHub Pages)
```bash
npm run build
# Upload frontend folder to Netlify or GitHub Pages
```

## 🔧 Troubleshooting

### CORS Error
- Check `CORS_ORIGIN` in backend `.env`
- Ensure frontend URL matches

### WebSocket Connection Failed
- Socket.io server running on port 3000?
- Check firewall settings

### Authentication Not Working
- Clear browser localStorage
- Check JWT_SECRET in `.env`
- Verify token format in Authorization header

### Port Already in Use
```bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill -9

# Kill process on port 5000
lsof -ti:5000 | xargs kill -9
```

## 📞 Support

For questions or issues:
1. Check error console (F12)
2. Review backend logs
3. Verify environment variables
4. Check API responses in Network tab

---

Happy betting! 🎲
