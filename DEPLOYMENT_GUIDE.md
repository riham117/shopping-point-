# 🚀 Flipkart Clone Deployment Guide

## 📋 Step 1: Frontend Deployment (Vercel)

### Method 1: Vercel Web Dashboard
1. **Visit**: https://vercel.com/new
2. **Import Git Repository**:
   - Connect your GitHub account
   - Select the Flipkart repository
3. **Configure Build Settings**:
   ```
   Framework Preset: Vite
   Build Command: npm run build
   Output Directory: dist
   Install Command: npm install
   ```
4. **Add Environment Variables**:
   ```
   VITE_SUPABASE_URL=your-actual-supabase-url
   VITE_SUPABASE_ANON_KEY=your-actual-supabase-key
   ```
5. **Deploy**: Click "Deploy"

### Method 2: Vercel CLI
```bash
# Install Vercel CLI
npm install -g vercel

# Login to Vercel
vercel login

# Deploy from client folder
cd client
vercel --prod
```

## 📋 Step 2: Backend Deployment

### Option 1: Render (Recommended)
1. **Visit**: https://render.com
2. **Sign up/Login** with GitHub
3. **Create New Web Service**:
   - Connect your GitHub repository
   - Root Directory: server
   - Build Command: npm install
   - Start Command: npm start
   - Port: 5000

### Option 2: Railway
1. **Visit**: https://railway.app
2. **New Project** → Deploy from GitHub
3. **Settings**:
   - Build Command: npm install
   - Start Command: npm start
   - Port: 5000

### Option 3: Heroku
```bash
# Install Heroku CLI
npm install -g heroku

# Login
heroku login

# Create app and deploy
cd server
heroku create flipkart-backend
git push heroku main
```

## 📋 Step 3: Update CORS in Backend

### Add this to your server CORS settings:
```javascript
const cors = require('cors');
app.use(cors({
  origin: ['https://your-vercel-domain.vercel.app', 'http://localhost:5173'],
  credentials: true
}));
```

## 📋 Step 4: Update Frontend URLs

### Update Supabase URL in production:
1. Get your Vercel domain from Vercel dashboard
2. Update CORS in Supabase to allow your Vercel domain
3. Update any hardcoded URLs in your code

## ✅ Deployment Checklist

- [ ] Update .env.production with actual Supabase credentials
- [ ] Build production version: `npm run build`
- [ ] Deploy frontend to Vercel
- [ ] Deploy backend to Render/Railway/Heroku
- [ ] Update CORS settings
- [ ] Test all features on deployed URL
- [ ] Update domain settings (if using custom domain)

## 🌐 Final URLs Structure

- **Frontend**: https://your-app.vercel.app
- **Backend**: https://your-backend.onrender.com
- **Database**: https://your-project.supabase.co
