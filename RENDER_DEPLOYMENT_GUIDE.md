# 🚀 Complete Render Deployment Guide

This guide will help you deploy both the backend and frontend of your job portal application on Render.

## 📋 Prerequisites

1. **Render Account**: Sign up at [render.com](https://render.com) (free tier available)
2. **MongoDB Database**: 
   - Use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (free tier available)
   - Get your connection string (MONGODB_URI)
3. **Cloudinary Account**: 
   - Sign up at [cloudinary.com](https://cloudinary.com) (free tier available)
   - Get your Cloud Name, API Key, and API Secret
4. **GitHub Repository**: Push your code to GitHub

---

## 🔧 Step 1: Deploy Backend

### 1.1 Create New Web Service

1. Go to [Render Dashboard](https://dashboard.render.com)
2. Click **"New +"** → **"Web Service"**
3. Connect your GitHub repository (if not already connected)
4. Select your repository: `jobportal-yt-main`

### 1.2 Configure Backend Service

**Basic Settings:**
- **Name**: `jobportal-backend` (or any name you prefer)
- **Environment**: `Node`
- **Region**: Choose closest to you (e.g., `Oregon (US West)`)
- **Branch**: `main` (or your default branch)
- **Root Directory**: `backend`
- **Runtime**: `Node`
- **Build Command**: `npm install`
- **Start Command**: `npm start`
- **Plan**: `Free` (or upgrade if needed)

### 1.3 Set Environment Variables

Click on **"Environment"** tab and add these variables:

| Key | Value | Description |
|-----|-------|-------------|
| `NODE_ENV` | `production` | Environment mode |
| `PORT` | `4000` | Server port (Render will override this, but set it anyway) |
| `MONGODB_URI` | `mongodb+srv://...` | Your MongoDB Atlas connection string |
| `SECRET_KEY` | `your-secret-key-here` | JWT secret (use a strong random string) |
| `CLOUDINARY_CLOUD_NAME` | `your-cloud-name` | From Cloudinary dashboard |
| `CLOUDINARY_API_KEY` | `your-api-key` | From Cloudinary dashboard |
| `CLOUDINARY_API_SECRET` | `your-api-secret` | From Cloudinary dashboard |
| `FRONTEND_URL` | `https://your-frontend-name.onrender.com` | **Set this AFTER frontend is deployed** |

**Important Notes:**
- For `SECRET_KEY`, generate a random string (you can use: `openssl rand -base64 32`)
- For `MONGODB_URI`, format: `mongodb+srv://username:password@cluster.mongodb.net/dbname?retryWrites=true&w=majority`
- `FRONTEND_URL` should be set after frontend deployment (see Step 2)

### 1.4 Deploy Backend

1. Click **"Create Web Service"**
2. Wait for deployment to complete (5-10 minutes)
3. **Copy your backend URL** - it will look like: `https://jobportal-backend-xxxx.onrender.com`
   - ⚠️ **Save this URL!** You'll need it for the frontend

### 1.5 Verify Backend

1. Open your backend URL in browser
2. You should see a response or error (this is normal - the root route might not be defined)
3. Test an API endpoint: `https://your-backend-url.onrender.com/api/v1/user/test`
   - If you get a response (even 404), the backend is running!

---

## 🎨 Step 2: Deploy Frontend

### 2.1 Create New Static Site

1. In Render Dashboard, click **"New +"** → **"Static Site"**
2. Select your repository: `jobportal-yt-main`

### 2.2 Configure Frontend Service

**Basic Settings:**
- **Name**: `jobportal-frontend` (or any name you prefer)
- **Branch**: `main` (or your default branch)
- **Root Directory**: `frontend`
- **Build Command**: `npm install && npm run build`
- **Publish Directory**: `dist`
- **Plan**: `Free` (or upgrade if needed)

### 2.3 Set Environment Variables

Click on **"Environment"** tab and add:

| Key | Value | Description |
|-----|-------|-------------|
| `VITE_API_URL` | `https://your-backend-url.onrender.com` | **Use your actual backend URL from Step 1.4** |

**Important:**
- Replace `your-backend-url.onrender.com` with your actual backend URL
- Do NOT include trailing slash
- Example: `https://jobportal-backend-xxxx.onrender.com`

### 2.4 Deploy Frontend

1. Click **"Create Static Site"**
2. Wait for deployment to complete (5-10 minutes)
3. **Copy your frontend URL** - it will look like: `https://jobportal-frontend-xxxx.onrender.com`

### 2.5 Update Backend CORS

Now go back to your **Backend Service**:

1. Open **"Environment"** tab
2. Update `FRONTEND_URL` to your frontend URL: `https://jobportal-frontend-xxxx.onrender.com`
3. Click **"Save Changes"**
4. Render will automatically redeploy the backend

---

## ✅ Step 3: Final Configuration

### 3.1 Update Backend CORS (if needed)

If your frontend URL is not in the allowed origins, you may need to update `backend/index.js`:

1. The CORS configuration already includes dynamic frontend URL from `FRONTEND_URL` env variable
2. If you still have CORS issues, add your frontend URL to the `allowedOrigins` array in `backend/index.js`

### 3.2 Verify Everything Works

1. **Open your frontend URL** in browser
2. **Open Developer Tools** (F12)
3. Go to **Console** tab - check for errors
4. Go to **Network** tab - try logging in or loading jobs
5. Verify API requests go to your backend URL (not localhost)

---

## 🔗 Your Deployment Links

After deployment, you'll have:

### Backend URL
```
https://jobportal-backend-xxxx.onrender.com
```
- API endpoints: `https://jobportal-backend-xxxx.onrender.com/api/v1/...`
- Health check: `https://jobportal-backend-xxxx.onrender.com/api/v1/user/test`

### Frontend URL
```
https://jobportal-frontend-xxxx.onrender.com
```
- This is your main application URL
- Share this with users

---

## 🐛 Troubleshooting

### Backend Issues

**❌ Build fails:**
- Check that `backend/package.json` has `"start": "node index.js"` script
- Verify all dependencies are in `package.json`
- Check build logs in Render dashboard

**❌ Backend crashes:**
- Check environment variables are all set correctly
- Verify MongoDB connection string is correct
- Check logs in Render dashboard → Logs tab

**❌ CORS errors:**
- Verify `FRONTEND_URL` is set correctly in backend environment
- Check that frontend URL matches exactly (including https://)
- Redeploy backend after updating `FRONTEND_URL`

### Frontend Issues

**❌ Still using localhost:**
- Verify `VITE_API_URL` is set in frontend environment variables
- **Redeploy frontend** after setting environment variable (important!)
- Clear browser cache (Ctrl+Shift+R)

**❌ Build fails:**
- Check that all dependencies are in `frontend/package.json`
- Verify build command: `npm install && npm run build`
- Check build logs in Render dashboard

**❌ API requests fail:**
- Verify `VITE_API_URL` matches your backend URL exactly
- Check backend is running and accessible
- Check browser console for CORS errors

### General Issues

**❌ Cookies not working:**
- Verify both frontend and backend are using HTTPS
- Check `NODE_ENV=production` is set in backend
- Verify `withCredentials: true` is set in axios requests (already done)

**❌ Images not uploading:**
- Verify Cloudinary credentials are correct
- Check Cloudinary environment variables in backend

---

## 📝 Environment Variables Checklist

### Backend (Web Service)
- [ ] `NODE_ENV` = `production`
- [ ] `PORT` = `4000`
- [ ] `MONGODB_URI` = Your MongoDB connection string
- [ ] `SECRET_KEY` = Your JWT secret
- [ ] `CLOUDINARY_CLOUD_NAME` = Your Cloudinary cloud name
- [ ] `CLOUDINARY_API_KEY` = Your Cloudinary API key
- [ ] `CLOUDINARY_API_SECRET` = Your Cloudinary API secret
- [ ] `FRONTEND_URL` = Your frontend URL (set after frontend deployment)

### Frontend (Static Site)
- [ ] `VITE_API_URL` = Your backend URL (from Step 1.4)

---

## 🎯 Quick Reference

### Backend Deployment
- **Type**: Web Service
- **Root Directory**: `backend`
- **Build Command**: `npm install`
- **Start Command**: `npm start`

### Frontend Deployment
- **Type**: Static Site
- **Root Directory**: `frontend`
- **Build Command**: `npm install && npm run build`
- **Publish Directory**: `dist`

### Important URLs to Save
1. Backend URL: `https://jobportal-backend-xxxx.onrender.com`
2. Frontend URL: `https://jobportal-frontend-xxxx.onrender.com`

---

## 🚨 Important Notes

1. **Free Tier Limitations:**
   - Services spin down after 15 minutes of inactivity
   - First request after spin-down takes 30-60 seconds
   - Consider upgrading to paid plan for production

2. **Environment Variables:**
   - Must redeploy after changing environment variables
   - Frontend build includes env vars at build time
   - Backend reads env vars at runtime

3. **Database:**
   - Make sure MongoDB Atlas allows connections from anywhere (0.0.0.0/0)
   - Or whitelist Render's IP addresses

4. **Security:**
   - Never commit `.env` files to Git
   - Use strong secrets for `SECRET_KEY`
   - Keep your MongoDB credentials secure

---

## ✨ Success!

Once deployed, your application will be live at:
- **Frontend**: `https://jobportal-frontend-xxxx.onrender.com`
- **Backend API**: `https://jobportal-backend-xxxx.onrender.com/api/v1/...`

Share the frontend URL with your users! 🎉
