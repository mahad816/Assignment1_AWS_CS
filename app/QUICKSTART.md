# 🚀 Quick Start Guide

## The 403 Error Was Fixed!

**Problem:** macOS AirPlay Receiver was using port 5000  
**Solution:** Changed app to use port 8000 instead

---

## Start the Application

### Method 1: Automatic (Recommended)
```bash
cd /Users/maddy/Desktop/CODE/UniEvent-AWS-Assignment/app
./start.sh
```

### Method 2: Manual
```bash
cd /Users/maddy/Desktop/CODE/UniEvent-AWS-Assignment/app
source venv/bin/activate
pip install -r requirements.txt
python main.py
```

---

## Access the Application

Open your browser to:
```
http://localhost:8000
```

**Not 5000!** We changed to port 8000 to avoid the macOS conflict.

---

## Test Endpoints

```bash
# Health check
curl http://localhost:8000/health

# Events API
curl http://localhost:8000/api/events

# Home page
curl http://localhost:8000/
```

---

## Troubleshooting

**If port 8000 is also taken:**
Edit `.env` and change:
```
APP_PORT=8000
```
to:
```
APP_PORT=9000
```
(or any other free port)

**If you see "Module not found":**
```bash
source venv/bin/activate
pip install -r requirements.txt
```

**If you want to use port 5000:**
Disable AirPlay Receiver in System Preferences → Sharing

---

## What You Should See

✅ Events from Ticketmaster displayed in cards  
✅ Event images (or placeholders)  
✅ Date, venue, and description for each event  
✅ Professional blue/purple gradient header

---

## Stop the Application

Press `CTRL+C` in the terminal where the app is running.

---

**Your credentials are working!** The API test was successful earlier.
Now the port conflict is fixed, so the app should load perfectly! 🎉
