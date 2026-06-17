# Deployment Checklist

## Before Deployment ✅

- [ ] All code committed to Git
- [ ] No hardcoded passwords or API keys (use `.env`)
- [ ] `.gitignore` file exists
- [ ] `vercel.json` in backend folder
- [ ] `package.json` has correct build commands
- [ ] No errors when running locally (`npm run dev`)

## Deployment Steps ✅

### Step 1: GitHub
- [ ] Create GitHub account (if not already)
- [ ] Create new repository: `investment-dashboard`
- [ ] Push local code to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/investment-dashboard.git
git branch -M main
git push -u origin main
```

### Step 2: Vercel Frontend
- [ ] Go to https://vercel.com
- [ ] Sign up with GitHub
- [ ] Import `investment-dashboard` repo
- [ ] Configure:
  - Root Directory: `./investment-dashboard`
  - Build Command: `npm run build`
  - Output Directory: `dist`
- [ ] Click "Deploy"
- [ ] Get Frontend URL

### Step 3: Vercel Backend
- [ ] In Vercel: "Add New" → "Project"
- [ ] Import same repo again
- [ ] Configure:
  - Root Directory: `./backend`
  - Build Command: `npm install`
  - Start Command: `npm start`
- [ ] Click "Deploy"
- [ ] Get Backend URL

### Step 4: Connect
- [ ] Update frontend `.env.production` with backend URL
- [ ] Redeploy frontend

## After Deployment ✅

### Test Everything
- [ ] Frontend loads at Vercel URL
- [ ] Can register new user
- [ ] Can login
- [ ] Can select plan
- [ ] Can see balance
- [ ] Admin can login
- [ ] Admin can see multiple users
- [ ] Admin can update balance
- [ ] Updated balance shows on user dashboard

### Monitor
- [ ] Check Vercel logs for errors
- [ ] Monitor backend API responses
- [ ] Check frontend console for errors (F12)

## Production Notes

### Current Setup
- ✅ Frontend: React/Vite on Vercel
- ✅ Backend: Node.js/Express on Vercel
- ✅ Database: JSON file (temporary)

### Recommended Next Steps
1. Replace JSON storage with real database (MongoDB/PostgreSQL)
2. Add JWT authentication
3. Add SSL certificates (Vercel provides automatically)
4. Set up monitoring/analytics
5. Add email notifications

## Vercel Console Commands

### View Logs
```bash
vercel logs --tail
```

### Redeploy
```bash
vercel deploy --prod
```

### Check Status
```bash
vercel status
```

## Quick Troubleshooting

**Frontend shows old version?**
- Hard refresh: Ctrl+Shift+R
- Clear cache in Vercel dashboard

**Backend API not responding?**
- Check Vercel backend logs
- Verify CORS settings
- Check environment variables

**Build failed?**
- Check Vercel deploy logs
- Run `npm run build` locally to test
- Ensure all dependencies in `package.json`

## Support

- Vercel Docs: https://vercel.com/docs
- Git Guide: https://git-scm.com/doc
- Node.js on Vercel: https://vercel.com/docs/concepts/functions/serverless-functions/node
