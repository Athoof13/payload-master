# 📱 Payload Master — Q2 Maldivian Airlines

**Centralized Load Control** | Aircraft Weight & Balance Calculator | PWA Web App

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-Proprietary-red)
![Status](https://img.shields.io/badge/status-Production-green)

---

## 🚀 Quick Start

### **Option 1: GitHub Pages (Recommended for Teams)**

#### Step 1: Create GitHub Repository
1. Go to [github.com](https://github.com) and sign in
2. Click **+ New repository**
3. Name it: `payload-master`
4. Description: `Payload Master - Q2 Maldivian Airlines`
5. Choose **Public** (for GitHub Pages free tier)
6. Click **Create repository**

#### Step 2: Upload Files
```bash
# Clone your repo
git clone https://github.com/yourusername/payload-master.git
cd payload-master

# Copy these 4 files into the folder:
# - index.html
# - manifest.json
# - service-worker.js
# - README.md (this file)

# Commit and push
git add .
git commit -m "Initial Payload Master deployment"
git push origin main
```

#### Step 3: Enable GitHub Pages
1. Go to your repository **Settings**
2. Scroll to **Pages** section
3. Under "Source", select **Deploy from a branch**
4. Choose **main** branch
5. Click **Save**
6. Wait 1-2 minutes for deployment
7. Your app is live at: `https://yourusername.github.io/payload-master`

**Share this URL with your team!** 🎉

---

### **Option 2: Netlify (Best UX)**

#### Step 1: Deploy via Netlify
1. Go to [netlify.com](https://netlify.com)
2. Click **Add new site → Import an existing project**
3. Connect your GitHub repository
4. Click **Deploy**
5. Your app is live at: `https://payload-master.netlify.app`

#### Step 2: Custom Domain (Optional)
1. In Netlify dashboard, go to **Domain settings**
2. Click **Add custom domain**
3. Enter your domain (e.g., `payload-master.yourdomain.mv`)
4. Follow DNS instructions

---

### **Option 3: Vercel**

1. Go to [vercel.com](https://vercel.com)
2. Click **Import Project**
3. Select your GitHub repository
4. Click **Deploy**
5. Your app is live at: `https://payload-master.vercel.app`

---

## 🔧 Local Development

### Run Locally
```bash
# Simple HTTP server (Python)
python -m http.server 8000

# Or Node.js
npx http-server

# Or npm
npm install -g serve
serve .
```

Then visit: `http://localhost:8000`

---

## 📖 User Guide

### Default Credentials
```
Username: admin
Password: 1234

OR

Username: lc1
Password: 1234
```

### Main Features

#### ✈️ **Calculator Tab**
- Aircraft type selection (auto-fills limits)
- Passenger configuration by class
- Fuel planning
- ULD & cargo management
- Real-time weight breakdown
- Underload/Overload alerts
- Seat blocking calculation

#### 🕐 **History Tab**
- Save flight calculations
- Filter by date/time
- Print PDF reports
- Export history

#### ⛽ **Fuel Tab**
- Per-aircraft fuel planning
- Route-based fuel auto-fill
- Add custom routes
- Real-time sync across users

#### 📦 **Cargo SBC Tab**
- Seat Block Calculator
- Volume & weight-based calculations
- Calculation history
- Print recommendations

#### ⚙️ **Admin Tab** (Admin/Supervisor Only)
- Aircraft master data
- Pantry codes & weights
- Crew standard weights
- Passenger weights by flight type
- ULD tare weights
- Hold weight limits
- User management & password reset
- Role-based access control

---

## 🔐 Security & Authentication

### Password Hashing
- All passwords are hashed using **SHA-256** before storage
- Default password hashes are pre-computed (never store plaintext)

### Role-Based Access
- **Admin**: Full system access, user management
- **Supervisor**: Data management, user creation
- **Load Controller**: Calculator & history access
- **Viewer**: Read-only access

### Session Management
- Sessions stored in **sessionStorage** (cleared on tab close)
- Auto-logout after 8 hours of inactivity
- Real-time online presence tracking

---

## ☁️ SharePoint Integration (Optional)

### Configure Live SharePoint Sync

1. Click **⚙️ SharePoint Settings** on login screen
2. Enter:
   - **SharePoint Site URL**: `https://yourcompany.sharepoint.com/sites/PayloadMaster`
   - **Client ID**: (from Azure AD App Registration)
   - **Tenant ID**: (your Microsoft 365 tenant)
3. Click **Save & Connect**

**Note**: For offline demo mode, leave as "Demo Mode" selected.

---

## 📊 Data Management

### Backup Data
All data is stored locally in **browser localStorage**. To back up:

```javascript
// Open browser DevTools Console and run:
localStorage // Shows all data
JSON.parse(localStorage.getItem('pm_db_history')) // View specific data
```

### Reset to Defaults
- In Admin panel, click **Reset Defaults**
- Restores all master data from factory settings

### Export Data
- History: **Print PDF** from History tab
- SBC: **Print** from Calculation History
- All data: Use browser DevTools to export localStorage

---

## 🌐 Offline Support

Payload Master is a **PWA (Progressive Web App)** with full offline capability:

✅ **Works offline** with cached data
✅ **Auto-sync** when connection restored
✅ **Install as app** on mobile/desktop
✅ **Local-first** data storage

### Install as App

#### Mobile (iOS/Android)
1. Open app in browser
2. Tap **Share** → **Add to Home Screen**
3. Or tap **📱 Install App** button

#### Desktop (Windows/Mac/Linux)
1. Open app in Chrome/Edge
2. Click **📱 Install App** in top bar
3. Or use browser menu → **Install**

---

## 🚨 Troubleshooting

### App Won't Load
- Clear browser cache (Ctrl+Shift+Delete)
- Hard refresh (Ctrl+Shift+R)
- Try incognito/private mode

### Data Not Syncing
- Check internet connection
- Click sync status button
- Check browser DevTools → Console for errors

### Login Issues
- Verify username/password spelling
- Default: `admin` / `1234`
- Check if user is active in Users admin panel

### Performance Issues
- Close other browser tabs
- Clear browser cache
- Reduce history entries (delete old flights)

---

## 📱 Mobile Optimization

Optimized for:
- ✅ iOS 13+ (iPhone, iPad)
- ✅ Android 8+ (all devices)
- ✅ Tablets (landscape orientation)
- ✅ Touch gestures
- ✅ Offline-first architecture

---

## 🔄 Real-Time Sync

Features:
- Multi-user presence indicators (who's online)
- Live data updates across tabs
- Automatic sync every 5 seconds
- Manual sync via status button
- Conflict resolution (last write wins)

---

## 📧 Support & Feedback

For issues or feature requests:
1. Check the troubleshooting section
2. Contact your IT administrator
3. Create a GitHub issue (if public repo)

---

## 📝 Version History

### v1.0.0 (2026-04-21)
- ✅ Initial release
- ✅ Full PWA support
- ✅ Offline capability
- ✅ Real-time multi-user sync
- ✅ SharePoint integration
- ✅ Complete payload calculator
- ✅ SBC calculator
- ✅ User management

---

## 🎨 Themes

Payload Master supports two themes:
- **Dark Mode** (Maldivian Aviation Navy)
- **Light Mode** (Daytime Cockpit)

Toggle with **◑ Theme** button in top bar.

---

## 📄 License

**Proprietary** — Q2 Maldivian Airlines
For authorized use only.

---

## 👥 Credits

**Built for:** Q2 Maldivian Airlines
**Last Updated:** 2026-04-21
**Maintained by:** Load Control Division

---

**Questions?** Contact your operations manager.

🚁 **Fly Safe!**