# Investment Dashboard - Quick Start Guide

## Running the Application

You now have two parts to run:

### 1. Backend Server

**Terminal 1 - Start the Backend:**
```bash
cd c:\Users\User\Desktop\crypto2\backend
npm run dev
```

The backend will start on `http://localhost:5000` and you'll see:
```
Server running on http://localhost:5000
```

### 2. Frontend Application

**Terminal 2 - Start the Frontend:**
```bash
cd c:\Users\User\Desktop\crypto2\investment-dashboard
npm run dev
```

The frontend will start on `http://localhost:5173` (or another port if 5173 is in use).

## Key Changes Made

### ✅ Fixed Admin Navigation
- Admin page now has a sidebar for easy navigation back to Dashboard
- Admin can go back and forth between Dashboard and Admin Panel without logging out

### ✅ Multi-User Support in Admin Panel
- Admin page now displays all registered users in a dropdown selector
- Admin can select different users and manage their balances and information
- Previous single-user limitation is removed

### ✅ Backend Setup
- Created Node.js/Express backend server
- Backend stores user data in `backend/data/users.json`
- API endpoints for authentication, user management, and balance updates
- Ready for database integration

## API Endpoints Available

### Auth
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Users
- `GET /api/users` - Get all users
- `GET /api/users/:email` - Get specific user
- `PUT /api/users/:email/balance` - Update balance
- `PUT /api/users/:email/plan` - Update plan

### Health
- `GET /api/health` - Check server status

## Data Storage

- **Frontend**: Still uses localStorage for session management
- **Backend**: Stores permanent user data in `backend/data/users.json`

## Next Steps (Optional Enhancements)

1. **Connect Frontend to Backend**: Update API calls to use backend endpoints
2. **Add JWT Authentication**: Implement token-based auth in backend
3. **Database Integration**: Replace JSON file storage with MongoDB or PostgreSQL
4. **Password Hashing**: Implement bcrypt for secure password storage
5. **Admin Controls**: Add approve/reject for deposit/withdrawal requests

## Troubleshooting

**Backend won't start?**
- Make sure port 5000 is not in use: `netstat -ano | findstr :5000`
- Kill the process using that port if needed

**Frontend API errors?**
- Make sure backend is running on `http://localhost:5000`
- Check CORS settings in `backend/server.js` if you get CORS errors

**Need to reinstall dependencies?**
```bash
# For backend
cd backend && npm install

# For frontend
cd investment-dashboard && npm install
```
