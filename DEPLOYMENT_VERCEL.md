# Deployment Guide - Vercel

## Prerequisites

You'll need:
1. **GitHub Account** (free) - to host your code
2. **Vercel Account** (free) - to deploy

## Step 1: Push Code to GitHub

### 1.1 Initialize Git Repository
```bash
cd c:\Users\User\Desktop\crypto2
git init
git config user.name "Your Name"
git config user.email "your.email@example.com"
```

### 1.2 Create `.gitignore` file (if not exists)
```bash
# In root directory (c:\Users\User\Desktop\crypto2)
node_modules/
.env
.env.local
dist/
build/
.DS_Store
*.log
```

### 1.3 Commit and Push to GitHub
```bash
git add .
git commit -m "Initial commit - Investment Dashboard with multi-user support"
git remote add origin https://github.com/YOUR_USERNAME/investment-dashboard.git
git branch -M main
git push -u origin main
```

## Step 2: Deploy Frontend to Vercel

### 2.1 Go to Vercel
- Visit: https://vercel.com
- Click "Sign Up" → Choose "Continue with GitHub"
- Authorize Vercel to access your GitHub

### 2.2 Deploy Frontend
- Click "Add New..." → "Project"
- Select `investment-dashboard` repo
- Framework: **Vite**
- Root Directory: `./investment-dashboard`
- Build Command: `npm run build`
- Output Directory: `dist`
- Click "Deploy"
- Wait for deployment to complete ✅

### 2.3 Get Frontend URL
After deployment, you'll get a URL like:
```
https://your-app.vercel.app
```

## Step 3: Deploy Backend to Vercel

### 3.1 Create `vercel.json` in backend folder
Create file: `c:\Users\User\Desktop\crypto2\backend\vercel.json`

```json
{
  "version": 2,
  "builds": [
    {
      "src": "server.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "server.js"
    }
  ],
  "env": {
    "NODE_ENV": "production",
    "PORT": "5000"
  }
}
```

### 3.2 Update backend `package.json`
Make sure your backend/package.json has:
```json
{
  "name": "investment-dashboard-backend",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "engines": {
    "node": "18.x"
  },
  ...
}
```

### 3.3 Deploy Backend
- In Vercel dashboard: "Add New..." → "Project"
- Select the repo again
- For root directory, set to: `./backend`
- Build Command: `npm install`
- Start Command: `npm start`
- Click "Deploy"
- Wait for deployment ✅

### 3.4 Get Backend URL
You'll get a URL like:
```
https://your-backend.vercel.app
```

## Step 4: Update Frontend to Use Online Backend

### 4.1 Create `.env` file in frontend
Create file: `c:\Users\User\Desktop\crypto2\investment-dashboard\.env.production`

```
VITE_API_URL=https://your-backend.vercel.app
```

### 4.2 Update API calls (optional)
If you want to use the backend instead of localStorage, create an API service file:
`src/services/api.js` (update to use environment variable)

### 4.3 Redeploy Frontend
- Go back to Vercel
- Go to `investment-dashboard` deployment
- Click "Deployments" → Most recent → Click "..." → "Redeploy"
- Or: Make a small change, commit, and push to GitHub (auto-deploys)

## Step 5: Verify Deployment

### 5.1 Test Frontend
- Go to your Vercel frontend URL
- Register a new user ✅
- Login ✅
- Select a plan ✅
- Check Admin panel ✅

### 5.2 Test Backend
- Visit `https://your-backend.vercel.app/api/health`
- Should see: `{ "message": "Backend is running" }`

## Step 6: Connect Frontend to Backend (Optional)

If you want the frontend to use the backend API instead of localStorage:

### 6.1 Update `src/services/api.js`
```javascript
const API_URL = process.env.VITE_API_URL || 'http://localhost:5000';

export const registerUser = async (name, email, password) => {
  const response = await fetch(`${API_URL}/api/auth/register`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name, email, password })
  });
  return response.json();
};

// ... more API functions
```

### 6.2 Update Register.jsx to use API
```javascript
import * as api from '../services/api';

const handleRegister = async (e) => {
  e.preventDefault();
  try {
    const result = await api.registerUser(name, email, password);
    if (result.user) {
      localStorage.setItem('loggedInUser', JSON.stringify(result.user));
      navigate('/dashboard');
    }
  } catch (error) {
    alert('Registration failed: ' + error.message);
  }
};
```

## Troubleshooting

### Backend not connecting
- Check CORS settings in `backend/server.js`
- Make sure frontend URL is whitelisted

### Build fails on Vercel
- Check error logs in Vercel dashboard
- Ensure all dependencies are in `package.json`
- Make sure no environment variables are hardcoded

### Data not persisting
- Backend uses JSON file storage (not persistent on Vercel)
- Next step: Add a database like MongoDB or PostgreSQL

## Next: Add Database (Recommended)

For production, replace JSON file storage with a real database:

### Option 1: MongoDB (Free tier available)
- Sign up at https://www.mongodb.com/cloud/atlas
- Create a free cluster
- Connect via connection string

### Option 2: PostgreSQL
- Use Neon (https://neon.tech) or Railway
- Free tier available

This will make data persist across server restarts.

## Summary

| Component | Deployed On | URL |
|-----------|-----------|-----|
| Frontend | Vercel | `https://your-app.vercel.app` |
| Backend | Vercel | `https://your-backend.vercel.app` |
| Database | (Optional) | MongoDB Atlas / Neon |

Your app is now **LIVE** online! 🎉
