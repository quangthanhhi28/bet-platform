# Testing Guide - BET Platform

## Quick Start

### 1. Start the Backend Server
```bash
cd bet-platform/backend
npm install
npm start
```
Server runs on: `http://localhost:3000`

### 2. Start Frontend (in another terminal)
```bash
cd bet-platform/frontend
# Use any local server (Python, Node, VS Code Live Server, etc.)
# Example with Python:
python -m http.server 5000
```
Frontend runs on: `http://localhost:5000`

---

## Testing Workflow

### Step 1: Landing Page (http://localhost:5000)
✅ **Expected Behaviors:**
- Professional hero section with call-to-action
- Features section shows 4 key features
- Process section explains 3 simple steps
- "Đăng ký ngay" (Register Now) button works
- "Đã có tài khoản? Đăng nhập" (Already have account? Login) link works

---

### Step 2: User Registration
1. Click "Đăng ký ngay" on landing page
2. Modal opens with registration form
3. Enter test data:
   - Username: `testuser123`
   - Email: `test@example.com`
   - Password: `Password123!`
   - Confirm Password: `Password123!`
4. Click "Đăng ký"

✅ **Expected Results:**
- Success message: "Đăng ký thành công!"
- Redirects to betting dashboard
- User logged in automatically

---

### Step 3: Betting Dashboard (http://localhost:5000/pages/home.html)
✅ **Expected Behaviors:**

#### Navigation
- Logo "BET•PLATFORM" visible
- Nav links: "Cá cược" (active), "Tài khoản", "Hỗ trợ"
- Username displayed in top-right
- Dark mode toggle (🌙) works
- Admin button hidden (normal user)
- Logout button present

#### Sidebar
- Filter options: "Sắp đá" (Upcoming), "Đang đá" (Live), "Kết thúc" (Finished)
- Wallet info displayed
- "Nạp tiền" (Deposit) button
- "Rút tiền" (Withdraw) button

#### Match Cards
- Show live matches with teams
- Display odds for different bet types
- Status badges (🔴 LIVE, Sắp đá, Kết thúc)
- Bet slip on right side

#### Deposit Modal
1. Click "Nạp tiền"
2. Select amount (10,000₫, 50,000₫, 100,000₫ or custom)
3. Select payment method (VNPay, Momo, Bank Transfer)
4. Click "Nạp tiền"
✅ Should update wallet balance

#### Withdraw Modal
1. Click "Rút tiền"
2. Enter amount
3. Select bank account
4. Click "Rút tiền"
✅ Should show withdrawal request status

---

### Step 4: Placing a Bet
1. On dashboard, click any bet option on match card
2. Bet slip appears on right side with:
   - Match info
   - Selected bet type and odds
   - Your potential winnings
   - "Đặt cược" button
3. Enter betting amount
4. Click "Đặt cược"

✅ **Expected Results:**
- Bet placed successfully
- Wallet balance updates
- Bet appears in bet slip history
- Toast message confirms

---

### Step 5: Account Management (http://localhost:5000/pages/account.html)
Click "Tài khoản" in navbar

#### Tab: Hồ sơ (Profile)
- Display user profile info
- Edit profile functionality
- Username, email shown
- Avatar section

#### Tab: Ví (Wallet)
- Current balance displayed
- Deposit button
- Withdraw button
- Transaction history

#### Tab: Cược (Bets)
- List of all user bets
- Bet status (Pending, Won, Lost)
- Odds and potential winnings
- Bet timestamp

#### Tab: Giao dịch (Transactions)
- Deposit history
- Withdrawal history
- Transaction amounts and dates
- Status (Pending, Completed, Cancelled)

#### Tab: Bảo mật (Security)
- Change password option
- Enable 2FA option
- Active sessions list
- Security recommendations

---

### Step 6: Admin Access (For Admin Users)

#### Prerequisites
- Create admin account OR manually update user role to 'admin' in backend mock data

#### Accessing Admin Panel

**Method 1: Direct URL**
- Navigate to: `http://localhost:5000/pages/admin.html`
- If not admin, redirected to landing page
- If admin, admin dashboard loads

**Method 2: Admin Button on Dashboard**
1. Login as admin user
2. Admin button appears in top navigation
3. Click "Admin" button
4. Navigates to admin dashboard

#### Admin Dashboard Features

**Tab 1: Dashboard (Thống kê)**
- Total users count
- Total deposits revenue
- Total withdrawals
- Total bets placed
- System profit
- Active bets

**Tab 2: Trận đấu (Matches)**
- List all matches
- Add new match modal:
  - Team 1 name
  - Team 2 name
  - Sport type
  - Start time
  - Odds for different bets
- Edit match details
- Delete match
- Update match status

**Tab 3: Người dùng (Users)**
- List all users
- User search functionality
- User info: username, email, role
- Manage user roles (Admin/User)
- User status (Active/Banned)
- Block/Unblock user functionality

**Tab 4: Cược (Bets)**
- List all system bets
- Bet details: user, match, amount, odds
- Bet status (Pending, Won, Lost)
- Cancel bet functionality
- Settle bet (mark as won/lost)

**Tab 5: Rút tiền (Withdrawals)**
- Pending withdrawal requests
- Withdrawal details: user, amount, bank
- Approve withdrawal
- Reject withdrawal with reason

**Tab 6: Logs (Activity Logs)**
- System activity logs
- Admin actions logged
- User actions logged
- Timestamp on all logs
- Filter logs by date/type

---

## Comprehensive Test Scenarios

### Scenario 1: New User Registration → Betting → Admin Access
```
1. Register new user
2. View betting dashboard
3. Place test bet
4. Check account/transactions
5. Admin manually changes role to 'admin'
6. Access admin panel
7. View admin dashboard stats
8. Manage matches/users/bets
```

### Scenario 2: Deposit/Withdrawal Flow
```
1. Login user
2. Check initial wallet balance
3. Click "Nạp tiền" (Deposit)
4. Deposit 100,000₫
5. Verify balance updated
6. Check transaction history
7. Click "Rút tiền" (Withdraw)
8. Request withdrawal of 50,000₫
9. As admin: Approve withdrawal
10. Verify balance updated
```

### Scenario 3: Complete Betting Experience
```
1. Login user
2. Browse matches on dashboard
3. Select different bet types
4. Place combo bet (multiple matches)
5. Monitor live match updates (WebSocket)
6. Check bet status in account
7. Win/lose scenario handled
```

### Scenario 4: Admin Management
```
1. Login as admin
2. View platform stats
3. Add new match
4. Create promotional bet odds
5. Manage user accounts (ban/unban)
6. Review withdrawal requests
7. Check activity logs
```

---

## API Endpoints Testing

### Authentication
```
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh
GET /api/auth/me
```

### Matches
```
GET /api/matches
GET /api/matches/:id
GET /api/matches/live
```

### Bets
```
POST /api/bets (place bet)
GET /api/bets (user bets)
GET /api/bets/:id
```

### Wallet
```
GET /api/wallet/balance
GET /api/wallet/transactions
POST /api/wallet/deposit
POST /api/wallet/withdraw
```

### Admin
```
GET /api/admin/dashboard
POST /api/admin/matches (create)
GET /api/admin/users
POST /api/admin/bets/cancel
POST /api/admin/withdrawals/approve
GET /api/admin/logs
```

---

## Mock Test Credentials

### Regular User
- Username: `testuser`
- Password: `Password123!`
- Email: `test@example.com`

### Admin User
- Username: `admin`
- Password: `Admin123!`
- Email: `admin@example.com`
- Role: `admin`

---

## Known Limitations (Current Mock Implementation)

⚠️ **These require database integration:**

1. **Data Persistence** - Resets on server restart
2. **Real Payment Processing** - Mock only (Stripe/Momo integration needed)
3. **Email Notifications** - Not implemented yet
4. **2FA** - UI ready, backend implementation pending
5. **WebSocket Updates** - Mock events (integrate real match APIs)
6. **Transaction History** - Limited to current session

---

## Browser Compatibility

✅ **Tested on:**
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

⚠️ **Responsive Design:**
- Desktop: 1920x1080, 1366x768, 1024x768
- Tablet: iPad (768x1024), iPad Pro (1024x1366)
- Mobile: iPhone 12 (390x844), Android (360x800)

---

## Performance Metrics

**Frontend:**
- Page load: < 2 seconds
- API response: < 500ms
- WebSocket connection: < 1 second

**Backend:**
- Request handling: < 100ms
- Database queries: < 50ms (mock data)
- Real-time updates: < 100ms

---

## Troubleshooting

### Issue: CORS Error
**Solution:** Ensure backend is running on localhost:3000 and frontend on localhost:5000

### Issue: WebSocket Connection Failed
**Solution:** Check Socket.io is properly initialized in server.js

### Issue: Admin Button Not Showing
**Solution:** Verify user.role is set to 'admin' in localStorage

### Issue: Bets Not Updating
**Solution:** Verify wallet has sufficient balance and WebSocket is connected

### Issue: Login Fails
**Solution:** Check credentials match mock data, ensure token storage works

---

## Success Criteria Checklist

- [ ] Landing page loads and displays correctly
- [ ] Registration/Login flow works
- [ ] User can view betting dashboard
- [ ] Matches display with correct odds
- [ ] Can place bets successfully
- [ ] Wallet balance updates correctly
- [ ] Account page shows all user info
- [ ] Transaction history displays
- [ ] Admin can access admin panel
- [ ] Admin can manage matches/users/bets
- [ ] Admin can approve/reject withdrawals
- [ ] Dark mode toggle works
- [ ] All responsive breakpoints work
- [ ] WebSocket receives updates
- [ ] Logout clears session
- [ ] Protected pages redirect unauthenticated users
- [ ] Admin pages redirect non-admin users

---

## Next Steps After Testing

1. **Database Integration** - Replace mock data with MySQL/MongoDB
2. **Payment Gateway** - Integrate Stripe/Momo/ZaloPay
3. **Email Service** - Add email notifications for transactions
4. **2FA Implementation** - Complete 2-factor authentication
5. **Production Deployment** - Deploy to AWS/GCP/Heroku
6. **Performance Optimization** - Database indexing, caching
7. **Security Audit** - Penetration testing, security review
8. **Analytics** - Add user behavior tracking

