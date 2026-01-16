# ⚡ Quick Deploy to Render

## 🎯 What You'll Get

After deployment, you'll have two URLs:

1. **Backend API**: `https://jobportal-backend-xxxx.onrender.com`
2. **Frontend App**: `https://jobportal-frontend-xxxx.onrender.com` ← **This is your main link!**

---

## 🚀 Deployment Steps (5 minutes)

### Step 1: Deploy Backend (2 min)

1. Go to [render.com](https://render.com) → **New +** → **Web Service**
2. Connect GitHub repo → Select `jobportal-yt-main`
3. Configure:
   - **Name**: `jobportal-backend`
   - **Root Directory**: `backend`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
4. Add Environment Variables:
   ```
   NODE_ENV=production
   PORT=4000
   MONGODB_URI=your-mongodb-connection-string
   SECRET_KEY=your-random-secret-key
   CLOUDINARY_CLOUD_NAME=your-cloud-name
   CLOUDINARY_API_KEY=your-api-key
   CLOUDINARY_API_SECRET=your-api-secret
   ```
5. Click **Create Web Service**
6. **Copy the URL** → `https://jobportal-backend-xxxx.onrender.com` ⚠️ **SAVE THIS!**

### Step 2: Deploy Frontend (2 min)

1. In Render → **New +** → **Static Site**
2. Select same repo: `jobportal-yt-main`
3. Configure:
   - **Name**: `jobportal-frontend`
   - **Root Directory**: `frontend`
   - **Build Command**: `npm install && npm run build`
   - **Publish Directory**: `dist`
4. Add Environment Variable:
   ```
   VITE_API_URL=https://jobportal-backend-xxxx.onrender.com
   ```
   ⚠️ **Use your actual backend URL from Step 1!**
5. Click **Create Static Site**
6. **Copy the URL** → `https://jobportal-frontend-xxxx.onrender.com` ⚠️ **SAVE THIS!**

### Step 3: Link Frontend to Backend (1 min)

1. Go back to **Backend Service** → **Environment**
2. Add/Update:
   ```
   FRONTEND_URL=https://jobportal-frontend-xxxx.onrender.com
   ```
   ⚠️ **Use your actual frontend URL from Step 2!**
3. Backend will auto-redeploy

---

## ✅ Done!

Your app is live at: **`https://jobportal-frontend-xxxx.onrender.com`**

---

## 🔍 Verify It Works

1. Open your frontend URL
2. Press F12 → Console tab
3. Should see: `🔍 API_BASE_URL: https://your-backend-url.onrender.com`
4. Try logging in or browsing jobs
5. Check Network tab - requests should go to backend URL (not localhost)

---

## 🆘 Need Help?

See detailed guide: `RENDER_DEPLOYMENT_GUIDE.md`
