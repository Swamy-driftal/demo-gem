# 🚀 Vercel Deployment Guide

This guide will help you deploy your Gemini Integration App to Vercel.

## 📋 Prerequisites

1. **Vercel Account**: Sign up at [vercel.com](https://vercel.com)
2. **GitHub Account**: Your code should be in a GitHub repository
3. **Gemini API Key**: Get your API key from [Google AI Studio](https://makersuite.google.com/app/apikey)

## 🚀 Deployment Steps

### Method 1: Deploy via Vercel Dashboard (Recommended)

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Ready for Vercel deployment"
   git push origin main
   ```

2. **Connect to Vercel**
   - Go to [vercel.com/dashboard](https://vercel.com/dashboard)
   - Click "New Project"
   - Import your GitHub repository
   - Vercel will auto-detect it's a Node.js project

3. **Configure Environment Variables**
   - In Vercel dashboard, go to your project
   - Go to "Settings" → "Environment Variables"
   - Add: `GEMINI_API_KEY` = `your_actual_api_key_here`
   - Make sure to set it for "Production", "Preview", and "Development"

4. **Deploy**
   - Click "Deploy" button
   - Wait for deployment to complete
   - Your app will be live at `https://your-project-name.vercel.app`

### Method 2: Deploy via Vercel CLI

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Deploy**
   ```bash
   vercel
   ```

4. **Set Environment Variables**
   ```bash
   vercel env add GEMINI_API_KEY
   # Enter your API key when prompted
   ```

5. **Deploy to Production**
   ```bash
   vercel --prod
   ```

## 🔧 Configuration Files

### vercel.json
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
      "src": "/",
      "dest": "/server.js"
    },
    {
      "src": "/logs",
      "dest": "/server.js"
    },
    {
      "src": "/api/(.*)",
      "dest": "/server.js"
    },
    {
      "src": "/(.*)",
      "dest": "/public/$1"
    }
  ]
}
```

### Environment Variables
- `GEMINI_API_KEY`: Your Gemini API key (required)
- `PORT`: Server port (optional, defaults to 3000)

## 🌐 Access Your Deployed App

After deployment, you'll get URLs like:
- **Production**: `https://your-project-name.vercel.app`
- **Main App**: `https://your-project-name.vercel.app/`
- **Log Dashboard**: `https://your-project-name.vercel.app/logs`

## 🔍 Troubleshooting

### Common Issues

1. **"API key not valid" Error**
   - Check if `GEMINI_API_KEY` is set correctly in Vercel dashboard
   - Ensure the API key is valid and has proper permissions

2. **"Module not found" Error**
   - Make sure all dependencies are in `package.json`
   - Check if `node_modules` is in `.gitignore`

3. **Static Files Not Loading**
   - Ensure files are in the `public/` directory
   - Check the `vercel.json` routes configuration

4. **Build Failures**
   - Check Vercel build logs in the dashboard
   - Ensure all required environment variables are set

### Debug Steps

1. **Check Build Logs**
   - Go to Vercel dashboard → Your project → "Functions" tab
   - Look for any error messages in the logs

2. **Test Environment Variables**
   - Add a simple endpoint to test if `GEMINI_API_KEY` is accessible
   - Check Vercel function logs

3. **Local Testing**
   ```bash
   vercel dev
   # Test locally with Vercel environment
   ```

## 📱 Features After Deployment

✅ **Gemini AI Chat**: `https://your-app.vercel.app/`  
✅ **Log Analysis Dashboard**: `https://your-app.vercel.app/logs`  
✅ **API Endpoints**: `https://your-app.vercel.app/api/gemini`  
✅ **Responsive Design**: Works on all devices  
✅ **Environment Variables**: Securely configured  

## 🔄 Updates and Redeployment

1. **Automatic Deployments**
   - Push to your main branch triggers automatic deployment
   - Vercel will rebuild and redeploy automatically

2. **Manual Redeployment**
   - Go to Vercel dashboard → Your project → "Deployments"
   - Click "Redeploy" on any deployment

3. **Environment Variable Updates**
   - Update in Vercel dashboard → Settings → Environment Variables
   - Redeploy to apply changes

## 🎉 Success!

Your Gemini Integration App is now live on Vercel! 

- **Main App**: Chat with Gemini AI
- **Log Dashboard**: Analyze logs with AI suggestions
- **Global CDN**: Fast loading worldwide
- **Auto-scaling**: Handles traffic spikes automatically

## 📞 Support

If you encounter issues:
1. Check Vercel documentation: [vercel.com/docs](https://vercel.com/docs)
2. Review build logs in Vercel dashboard
3. Test locally with `vercel dev`
