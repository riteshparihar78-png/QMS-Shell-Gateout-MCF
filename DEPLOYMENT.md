# QMS Backend Deployment Guide

## Quick Fix for "No module named 'backend'" Error

The error you encountered happens when Django can't locate the project module. Here's how to fix it:

### Build Commands for Different Platforms:

#### Render.com (Recommended)
**Build Command:**
```bash
pip install -r requirements.txt && python manage.py collectstatic --noinput && python manage.py migrate
```

**Start Command:**
```bash
gunicorn backend.wsgi:application
```

#### Railway.app
**Build Command:**
```bash
pip install -r requirements.txt && python manage.py collectstatic --noinput
```

**Deploy Command:**
```bash
python manage.py migrate && gunicorn backend.wsgi:application --bind 0.0.0.0:$PORT
```

#### Heroku
No build command needed - uses Procfile:
```
web: gunicorn backend.wsgi:application --log-file -
release: python manage.py migrate
```

### Environment Variables Required:

```bash
SECRET_KEY=your-secret-key-here
DEBUG=False
ALLOWED_HOSTS=your-domain.com
DATABASE_URL=postgresql://user:pass@host:port/dbname
```

### Project Structure Verification:

Make sure your project structure looks like this:

```
qms-backend/
├── manage.py              # Django management script (ROOT LEVEL)
├── requirements.txt       # Python dependencies
├── runtime.txt           # Python version
├── Procfile              # Deployment config
├── backend/              # Django project folder
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── qms/                  # Django app folder
    ├── __init__.py
    ├── models.py
    ├── views.py
    ├── urls.py
    ├── admin.py
    ├── apps.py
    ├── serializers.py
    └── migrations/
        └── __init__.py
```

### Common Issues and Solutions:

1. **"No module named 'backend'" Error:**
   - Ensure `manage.py` is at the root level
   - Verify `backend/` directory exists with `__init__.py`
   - Check that `DJANGO_SETTINGS_MODULE` points to `backend.settings`

2. **Database Connection Error:**
   - Set `DATABASE_URL` environment variable
   - Ensure PostgreSQL addon is connected

3. **Static Files Error:**
   - Add `whitenoise` to MIDDLEWARE
   - Run `collectstatic` in build command

### After Deployment:

1. **Create superuser:**
   ```bash
   python manage.py createsuperuser
   ```

2. **Access admin panel:**
   `https://your-domain.com/admin/`

3. **API endpoints:**
   - `https://your-domain.com/api/auth/login/`
   - `https://your-domain.com/api/coaches/`
   - `https://your-domain.com/api/inspections/`
