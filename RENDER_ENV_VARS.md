# Quick Reference: Render Environment Variables

Copy and paste these into Render Dashboard → Web Service → Environment:

## ⚙️ Required Variables

```
SECRET_KEY=qbqgx^e##v=&auxqx+zlyqr=ue31wu-i#$zfe-x*ci7@-hybv%
DEBUG=False
ALLOWED_HOSTS=smart-dairy-app.onrender.com
AI_API_KEY=AIzaSyARjxW3hmPw5II1uxmjSOPABxaEKpT5ArU
DATABASE_URL=postgresql://smartdairy:your_password@dpg-xxxxx.render.internal:5432/smartdairy
```

## 📝 Configuration Reminder

### PostgreSQL Database Setup
1. Create PostgreSQL database on Render
2. Copy the "External Database URL" from Render
3. Paste it as `DATABASE_URL` above

### Web Service Configuration
- **Build Command:** `pip install -r requirements.txt && python manage.py migrate && python manage.py collectstatic --no-input`
- **Start Command:** `gunicorn smart_dairy_platform.wsgi:application`
- **Python Version:** 3.12.1 (from runtime.txt)

### After Deployment
```bash
# Access Web Service Console on Render
python manage.py createsuperuser

# Then visit: https://your-app.onrender.com/admin
```

---

## ✅ Pre-Deployment Checklist

- [ ] Generated unique SECRET_KEY
- [ ] Created PostgreSQL database on Render
- [ ] Copied DATABASE_URL from PostgreSQL
- [ ] Set all environment variables in Render
- [ ] Committed changes to GitHub: `git push origin main`
- [ ] Connected GitHub repo to Render
- [ ] Configured Build & Start Commands
- [ ] Selected Python 3 environment
- [ ] Deployment started successfully

---

## 🔗 Important URLs (After Deployment)

- **App URL:** https://smart-dairy-app.onrender.com
- **Admin Panel:** https://smart-dairy-app.onrender.com/admin
- **Render Dashboard:** https://dashboard.render.com
