# 🚀 Render Deployment Guide

This guide will help you deploy your Gemini Integration App to Render.

## 📋 Prerequisites

1. **Render Account**: Sign up at [render.com](https://render.com)
2. **GitHub Account**: Your code should be in a GitHub repository
3. **Gemini API Key**: Get your API key from [Google AI Studio](https://makersuite.google.com/app/apikey)

## 🚀 Deployment Steps

### Method 1: Deploy via Render Dashboard (Recommended)

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Ready for Render deployment"
   git push origin main
   ```

2. **Connect to Render**
   - Go to [render.com/dashboard](https://render.com/dashboard)
   - Click "New +" → "Web Service"
   - Connect your GitHub repository
   - Render will auto-detect it's a Node.js project

3. **Configure Your Service**
   - **Name**: `gemini-integration-app` (or your preferred name)
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Free (or Starter for production)

4. **Set Environment Variables**
   - In the "Environment" section, add:
   - `GEMINI_API_KEY` = `your_actual_api_key_here`
   - `NODE_ENV` = `production`

5. **Deploy**
   - Click "Create Web Service"
   - Wait for deployment to complete
   - Your app will be live at `https://your-app-name.onrender.com`

### Method 2: Deploy via render.yaml (Blueprints)

1. **Push with render.yaml**
   ```bash
   git add .
   git commit -m "Add Render configuration"
   git push origin main
   ```

2. **Create Blueprint**
   - Go to [render.com/dashboard](https://render.com/dashboard)
   - Click "New +" → "Blueprint"
   - Select your repository
   - Render will use the `render.yaml` configuration

3. **Set Environment Variables**
   - Add `GEMINI_API_KEY` in the dashboard
   - Deploy automatically

## 🔧 Configuration Files

### render.yaml
```yaml
services:
  - type: web
    name: gemini-integration-app
    env: node
    plan: free
    buildCommand: npm install
    startCommand: npm start
    envVars:
      - key: GEMINI_API_KEY
        sync: false
      - key: NODE_ENV
        value: production
    healthCheckPath: /
```

### Environment Variables
- `GEMINI_API_KEY`: Your Gemini API key (required)
- `NODE_ENV`: Set to `production` (optional)

## 🌐 Access Your Deployed App

After deployment, you'll get URLs like:
- **Main App**: `https://your-app-name.onrender.com/`
- **Log Dashboard**: `https://your-app-name.onrender.com/logs`
- **API Endpoint**: `https://your-app-name.onrender.com/api/gemini`

## 🔍 Troubleshooting

### Common Issues

1. **"Application failed to start" Error**
   - Check if `GEMINI_API_KEY` is set correctly
   - Verify the start command is `npm start`
   - Check Render logs for specific errors

2. **"Module not found" Error**
   - Ensure all dependencies are in `package.json`
   - Check if `node_modules` is in `.gitignore`
   - Verify build command is `npm install`

3. **"Port binding" Error**
   - Render automatically sets `PORT` environment variable
   - Your app should use `process.env.PORT || 3000`

4. **Static Files Not Loading**
   - Ensure files are in the `public/` directory
   - Check if the static middleware is configured correctly

### Debug Steps

1. **Check Render Logs**
   - Go to Render dashboard → Your service → "Logs" tab
   - Look for error messages during build or runtime

2. **Test Environment Variables**
   - Add a simple endpoint to test if `GEMINI_API_KEY` is accessible
   - Check Render logs for environment variable values

3. **Local Testing**
   ```bash
   npm start
   # Test locally with production environment
   ```

## 📱 Features After Deployment

✅ **Gemini AI Chat**: `https://your-app.onrender.com/`  
✅ **Log Analysis Dashboard**: `https://your-app.onrender.com/logs`  
✅ **API Endpoints**: `https://your-app.onrender.com/api/gemini`  
✅ **Responsive Design**: Works on all devices  
✅ **Environment Variables**: Securely configured  
✅ **Auto-scaling**: Handles traffic automatically  

## 🔄 Updates and Redeployment

1. **Automatic Deployments**
   - Push to your main branch triggers automatic deployment
   - Render will rebuild and redeploy automatically

2. **Manual Redeployment**
   - Go to Render dashboard → Your service → "Manual Deploy"
   - Click "Deploy latest commit"

3. **Environment Variable Updates**
   - Update in Render dashboard → Your service → "Environment"
   - Redeploy to apply changes

## 💰 Render Pricing

### Free Tier
- **750 hours/month** (enough for small apps)
- **Sleeps after 15 minutes** of inactivity
- **Cold start** when waking up
- **Perfect for development/testing**

### Starter Plan ($7/month)
- **Always running** (no sleep)
- **Faster cold starts**
- **Better for production**

## 🎉 Success!

Your Gemini Integration App is now live on Render! 

- **Main App**: Chat with Gemini AI
- **Log Dashboard**: Analyze logs with AI suggestions
- **Global CDN**: Fast loading worldwide
- **Auto-scaling**: Handles traffic spikes automatically

## 📞 Support

If you encounter issues:
1. Check Render documentation: [render.com/docs](https://render.com/docs)
2. Review build logs in Render dashboard
3. Test locally with `npm start`
4. Check Render community forums

## 🔄 Migration from Vercel

If you're migrating from Vercel:
1. **Remove Vercel files**: `vercel.json` (optional)
2. **Keep your code**: No changes needed to your app
3. **Update environment**: Set `GEMINI_API_KEY` in Render
4. **Deploy**: Follow the steps above

Render is excellent for Node.js apps and provides great performance with automatic scaling!
