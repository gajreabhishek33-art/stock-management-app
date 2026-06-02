# Stock Management & Analysis Web Application

A complete full-stack web application for stock management and analysis. Perfect for a final year project!

## 🎯 Features

✅ **User Authentication**
- Register & Login system
- JWT token-based security
- Password encryption

✅ **Stock Management**
- Add new stocks to the system
- View all available stocks
- Track current prices & market changes

✅ **Portfolio Management**
- Add stocks to your portfolio
- Track your investments
- View portfolio value & holdings
- Remove stocks from portfolio

✅ **Transaction History**
- Track all buy/sell transactions
- View transaction details
- Complete audit trail

✅ **Modern UI**
- Responsive design
- Beautiful gradient interface
- Real-time updates
- Mobile-friendly

## 🛠️ Tech Stack

### Frontend
- **React** - UI framework
- **Vite** - Build tool
- **Axios** - HTTP client

### Backend
- **Node.js** - Runtime
- **Express.js** - Server framework
- **SQLite** - Database
- **JWT** - Authentication

## 🚀 Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Backend Server
```bash
npm run dev
```
Backend: http://localhost:5000

### 3. Run Frontend (in another terminal)
```bash
cd src && npm install && npm run dev
```
Frontend: http://localhost:3000

## 📖 API Endpoints

### Authentication
- `POST /api/auth/register` - Register
- `POST /api/auth/login` - Login

### Stocks
- `GET /api/stocks` - Get all stocks
- `POST /api/stocks` - Add new stock

### Portfolio
- `GET /api/portfolio` - Get portfolio
- `POST /api/portfolio/add` - Add to portfolio
- `DELETE /api/portfolio/:id` - Remove from portfolio

## 🎯 How to Use

1. **Register** - Create new account
2. **Add Stocks** - Go to "Add Stock" tab
3. **View Stocks** - Check all available stocks
4. **Add to Portfolio** - Click "Add to Portfolio"
5. **Manage** - View and manage your holdings

## 📊 Sample Stocks

- RELIANCE - Reliance Industries
- TCS - Tata Consultancy Services
- INFY - Infosys
- WIPRO - Wipro Limited
- HCLTECH - HCL Technologies

## 📚 Project Structure

```
├── routes/
│   ├── auth.js
│   ├── stocks.js
│   └── portfolio.js
├── src/
│   ├── components/
│   │   ├── StockList.jsx
│   │   ├── Portfolio.jsx
│   │   └── AddStock.jsx
│   ├── pages/
│   │   ├── Auth.jsx
│   │   └── Dashboard.jsx
│   ├── App.jsx
│   └── main.jsx
├── server.js
├── package.json
└── vite.config.js
```

## 🔐 Security

✓ JWT Authentication
✓ Password Hashing
✓ Secure API Endpoints
✓ CORS Protection

## 📝 Database Schema

- **users** - User accounts
- **stocks** - Stock data
- **portfolio** - User holdings
- **transactions** - Buy/Sell history

## 🚀 Deployment

### For Heroku:
1. Create account on Heroku
2. Create new app
3. Connect GitHub repo
4. Deploy!

### For Vercel (Frontend):
1. Push code to GitHub
2. Connect to Vercel
3. Auto-deploy on push

## ✨ Next Steps

- Add real stock market API integration
- Create advanced charts
- Add more analysis tools
- Mobile app version
- Deploy to production

## 📄 License

MIT License

---

Made with ❤️ for learning!
