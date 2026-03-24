# Smart Dairy - Production Deployment Guide

## 🚀 Deploying to Render

This guide walks you through deploying the Smart Dairy Django application to Render.

### Prerequisites
- GitHub account with the SmartDairy repository
- Render account (https://render.com)
- A PostgreSQL database (Render provides free tier)

### Step 1: Prepare Your Repository

Ensure these files are in your repository root:
- ✅ `Procfile` - Render deployment instructions
- ✅ `requirements.txt` - Python dependencies (updated with production packages)
- ✅ `runtime.txt` - Python version specification
- ✅ `.env.example` - Environment variable template
- ✅ `smart_dairy_platform/settings.py` - Updated for production

### Step 2: Create Environment Variables in Render

1. Go to Render Dashboard → New Web Service
2. Connect your GitHub repository
3. Configure the following in Environment section:

```
SECRET_KEY=<generate-a-secure-key-here>
DEBUG=False
ALLOWED_HOSTS=yourdomain.onrender.com,www.yourdomain.onrender.com
DATABASE_URL=<PostgreSQL URL from Render>
AI_API_KEY=<your-google-generative-ai-key>
```

**To generate a SECRET_KEY:**
```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

### Step 3: Create PostgreSQL Database (Optional but Recommended)

1. In Render Dashboard, create a new PostgreSQL database
2. Copy the connection string (DATABASE_URL)
3. Add it to your Web Service environment variables

### Step 4: Configure Render Web Service

- **Name:** smart-dairy (or your preferred name)
- **Runtime:** Python 3
- **Build Command:** `pip install -r requirements.txt && python manage.py migrate && python manage.py collectstatic --no-input`
- **Start Command:** `gunicorn smart_dairy_platform.wsgi:application`
- **Instance Type:** Free (or Starter Pro)
- **Auto-deploy:** Yes

### Step 5: Deploy

Push your changes to GitHub:
```bash
git add .
git commit -m "Production configuration for Render deployment"
git push origin main
```

Render will automatically deploy when you push to main branch.

### Step 6: Verify Deployment

1. Check Render dashboard for deployment logs
2. Visit your app URL: `https://yourappname.onrender.com`
3. Monitor logs: Render Dashboard → Logs tab

### Common Issues & Solutions

#### Issue: Static files not loading
- Ensure `STATICFILES_STORAGE` is set to WhiteNoise
- Run: `python manage.py collectstatic`

#### Issue: Database errors
- Verify `DATABASE_URL` is set correctly
- Check PostgreSQL connection in environment variables

#### Issue: 500 errors
- Check Render logs for detailed error messages
- Verify all environment variables are set
- Ensure SECRET_KEY is not the development key

### Security Checklist

- ✅ `DEBUG=False` in production
- ✅ `SECRET_KEY` is unique and strong (not the insecure one from repo)
- ✅ All environment variables are configured
- ✅ HTTPS is enforced (`SECURE_SSL_REDIRECT=True`)
- ✅ Database is PostgreSQL (not SQLite)

### Local Development

To test production-like settings locally:

```bash
# Create local .env file
cp .env.example .env

# Set to production mode
echo "DEBUG=False" >> .env
echo "SECRET_KEY=your-test-secret-key" >> .env

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Collect static files
python manage.py collectstatic

# Test with gunicorn
gunicorn smart_dairy_platform.wsgi:application
```

### Next Steps

1. **Database Backup:** Set up automated backups in Render
2. **Monitoring:** Enable error tracking (integrates with Sentry)
3. **Custom Domain:** Point your custom domain to Render
4. **HTTPS:** Automatically provided by Render

### Support

- Render Docs: https://render.com/docs
- Django Deployment: https://docs.djangoproject.com/en/5.2/howto/deployment/
