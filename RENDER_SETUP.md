# RENDER DEPLOYMENT SETUP - PostgreSQL Edition

## 📋 Deployment Checklist

### Step 1: Push Changes to GitHub ✅
```bash
cd /workspaces/SmartDairy
git add .
git commit -m "Production setup with PostgreSQL for Render"
git push origin main
```

### Step 2: Create Free PostgreSQL Database on Render

1. Go to https://render.com (sign up if needed)
2. Dashboard → Click **New +** → **PostgreSQL**
3. Fill in:
   - **Name:** `smart-dairy-db` (or choose your name)
   - **Database:** `smartdairy`
   - **User:** `smartdairy` (optional)
   - **Region:** Pick closest to you
   - **Keep backup:** No (for free tier)
4. Click **Create Database**
5. **COPY** the connection string (looks like: `postgresql://user:password@host:5432/smartdairy`)

### Step 3: Create Web Service on Render

1. Dashboard → **New +** → **Web Service**
2. **Connect GitHub Repository**
   - Search for `SmartDairy`
   - Click **Connect**
3. Configure Service:
   - **Name:** `smart-dairy-app` (or your choice)
   - **Environment:** `Python 3`
   - **Region:** Same as database
   - **Branch:** `main`
   - **Build Command:**
     ```
     pip install -r requirements.txt && python manage.py migrate && python manage.py collectstatic --no-input
     ```
   - **Start Command:**
     ```
     gunicorn smart_dairy_platform.wsgi:application
     ```

### Step 4: Add Environment Variables

In Render Dashboard → Web Service → **Environment**, add:

```
# Required - Generate new secret key
SECRET_KEY=your-unique-secret-key-here

# Database Connection (from PostgreSQL database created in Step 2)
DATABASE_URL=postgresql://user:password@host:5432/smartdairy

# Django Settings
DEBUG=False
ALLOWED_HOSTS=smart-dairy-app.onrender.com

# AI API Key (from your Google Cloud)
AI_API_KEY=AIzaSyARjxW3hmPw5II1uxmjSOPABxaEKpT5ArU
```

**To generate SECRET_KEY:**
```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

### Step 5: Deploy

1. Select instance type: **Free** (suitable for testing)
2. Click **Create Web Service**
3. Render will automatically deploy from your GitHub repo
4. Monitor the build in the **Logs** tab

### Step 6: Access Your App

Once deployed, your app will be live at:
```
https://smart-dairy-app.onrender.com
```

---

## 🔍 Testing Deployment

### View Logs
- Render Dashboard → Web Service → **Logs**
- Check for errors during build/deployment

### Common Issues & Fixes

**Issue: Database connection failed**
- Verify DATABASE_URL is correct in Environment variables
- Check PostgreSQL database is in "Available" state

**Issue: Migrations failed**
- Check logs for specific error
- Ensure database credentials are correct

**Issue: Static files not loading**
- Confirm `collectstatic` completed successfully
- Check WhiteNoise is in MIDDLEWARE

**Issue: App keeps restarting**
- Check for syntax errors in logs
- Verify all environment variables are set

---

## 🛠️ Local Testing (Optional)

To test production settings locally before deploying:

```bash
# Create .env file
cp .env.example .env

# Edit .env with PostgreSQL connection
# DATABASE_URL=postgresql://user:password@localhost:5432/smartdairy
# DEBUG=False
# SECRET_KEY=your-test-key

# Install and test
pip install -r requirements.txt
python manage.py migrate
python manage.py collectstatic --no-input

# Run with gunicorn
gunicorn smart_dairy_platform.wsgi:application
```

---

## 📊 Project Structure Ready for Production

✅ `Procfile` - Deployment instructions
✅ `runtime.txt` - Python version (3.12.1)
✅ `requirements.txt` - All dependencies
✅ `smart_dairy_platform/settings.py` - Production config
✅ `.env.example` - Environment template
✅ `.gitignore` - Protects secrets
✅ `staticfiles/` - Compiled static files

---

## 🚀 After Deployment

1. **Create Admin User**
   ```
   Render → Web Service → Console
   python manage.py createsuperuser
   ```

2. **Access Admin Panel**
   ```
   https://your-app.onrender.com/admin
   ```

3. **Monitor Performance**
   - Check Render Dashboard metrics
   - Review logs regularly

4. **Custom Domain (Optional)**
   - Render Dashboard → Settings
   - Add your custom domain

---

## 📞 Support Links

- Render Docs: https://render.com/docs
- Django PostgreSQL: https://docs.djangoproject.com/en/5.2/ref/databases/#postgresql-notes
- Environment Variables: https://render.com/docs/environment-variables

You're all set! 🎉
