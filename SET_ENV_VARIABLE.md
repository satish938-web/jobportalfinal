# How to Set VITE_API_URL on Render

## Step-by-Step Guide

### 1. Go to Render Dashboard
- Log in to [render.com](https://render.com)
- Navigate to your **Static Site** (frontend) service

### 2. Open Environment Settings
- Click on your frontend service name
- Go to **"Environment"** tab (in the left sidebar)
- Or click **"Environment"** button at the top

### 3. Add Environment Variable
- Click **"Add Environment Variable"** button
- **Key:** `VITE_API_URL`
- **Value:** `https://jobportal-2-8nej.onrender.com` (replace with your actual backend URL)
- Click **"Save Changes"**

### 4. Redeploy (IMPORTANT!)
Environment variables only work after a rebuild:
- Click **"Manual Deploy"** button
- Select **"Deploy latest commit"**
- Wait for deployment to complete

## Verify It's Working

### Method 1: Check Browser Console
1. Open your deployed frontend URL
2. Press `F12` to open Developer Tools
3. Go to **Console** tab
4. Type: `console.log(import.meta.env.VITE_API_URL)`
5. You should see your backend URL (not `undefined`)

### Method 2: Check Network Tab
1. Open your deployed frontend URL
2. Press `F12` → **Network** tab
3. Try to login or load jobs
4. Look at the requests - they should go to:
   - ✅ `https://your-backend-url.onrender.com/api/v1/...`
   - ❌ NOT `http://localhost:4000/...`

### Method 3: Add Debug Code (Temporary)
Add this to `frontend/src/utils/constant.js` temporarily:

```javascript
const API_BASE_URL = import.meta.env.VITE_API_URL || "http://localhost:4000";

// Debug: Check if env variable is loaded
console.log("VITE_API_URL:", import.meta.env.VITE_API_URL);
console.log("API_BASE_URL:", API_BASE_URL);

export const USER_API_END_POINT = `${API_BASE_URL}/api/v1/user`;
// ... rest of the code
```

After checking, remove the console.log statements.

## Common Issues

### ❌ Still seeing localhost?
- **Problem:** Environment variable not set or not redeployed
- **Solution:** 
  1. Double-check the variable name is exactly `VITE_API_URL` (case-sensitive)
  2. Make sure you redeployed after adding the variable
  3. Clear browser cache and hard refresh (Ctrl+Shift+R)

### ❌ Variable shows as undefined?
- **Problem:** Variable name might be wrong or not saved
- **Solution:**
  1. Check spelling: `VITE_API_URL` (must start with `VITE_` for Vite)
  2. Make sure there are no extra spaces
  3. Redeploy after adding the variable

### ❌ Build fails?
- **Problem:** Syntax error in environment variable value
- **Solution:**
  1. Make sure the URL doesn't have quotes around it
  2. Make sure it's a valid URL format
  3. Check for any special characters

## Quick Reference

**Variable Name:** `VITE_API_URL`  
**Example Value:** `https://jobportal-2-8nej.onrender.com`  
**Where to Set:** Render Dashboard → Static Site → Environment  
**Important:** Must redeploy after setting!
