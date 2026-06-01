# ✈ Safar AI – Private Trip Planner (Android PWA)

Your AI-powered personal travel planner. Works as an installable app on Android phones.

## Features
- 🤖 AI trip planning (Claude AI)
- 🏨 Hotel search via Booking.com
- 🗓 Day-by-day itinerary
- 💰 Budget estimator
- ✈ Transport suggestions (flights, trains, buses)
- 🎯 Activity recommendations
- 💡 Travel tips
- 📱 Installable on Android (PWA)
- 📶 Works offline (cached assets)
- 💾 Save & revisit trip plans
- 🌍 India + International destinations

---

## 🚀 Deploy for FREE in 5 Minutes

### Option 1: GitHub Pages (Recommended - Free Forever)

1. **Create a free GitHub account** at github.com
2. **Create a new repository** named `safar-ai` (make it Public)
3. **Upload all files** from this folder to the repository
4. **Enable GitHub Pages**:
   - Go to repo → Settings → Pages
   - Source: `GitHub Actions`
   - Save
5. **Your app URL**: `https://YOUR_USERNAME.github.io/safar-ai`

That's it! It auto-deploys on every update.

### Option 2: Netlify (Free, even easier)

1. Go to **netlify.com** → Sign up free
2. Drag and drop this entire folder onto Netlify
3. Get instant URL like `safar-ai-xyz.netlify.app`
4. Custom domain: add your own domain free

### Option 3: Vercel (Free)

```bash
npm install -g vercel
cd safar-ai
vercel --prod
```

---

## 📱 Install on Android Phone

1. Open your app URL in **Chrome** on Android
2. Tap the **banner** that appears: "Add Safar AI to home screen"
3. OR tap Chrome menu (⋮) → **"Add to Home Screen"**
4. The app appears on your home screen like a native app!

---

## 🔑 Setup Your API Key

1. Get a free Anthropic API key at **console.anthropic.com**
   - New accounts get free credits ($5)
2. Open the app → tap **Profile (👤)** → **API Key**
3. Paste your key (starts with `sk-ant-`)
4. Tap **Save API Key**

Your key is stored locally on your phone only.

---

## 📁 File Structure

```
safar-ai/
├── index.html          # Main app (single page)
├── manifest.json       # PWA manifest (makes it installable)
├── sw.js               # Service worker (offline support)
├── css/
│   └── app.css         # All styles
├── js/
│   └── app.js          # All logic + AI calls
├── icons/
│   ├── icon-192.png    # App icon
│   └── icon-512.png    # App icon (large)
└── .github/
    └── workflows/
        └── deploy.yml  # Auto-deploy to GitHub Pages
```

---

## 🤖 AI Model

Uses **Claude Sonnet 4** (claude-sonnet-4-20250514)
- Very low hallucination rate
- Structured JSON output
- Deep knowledge of India travel

---

## 🔧 Customize

Edit `js/app.js`:
- Change default city: search for `'Pune'`
- Add family members: edit `STATE.family`
- Add destinations: edit `INDIA_DESTINATIONS` and `INTL_DESTINATIONS`
- Change AI model: edit `model: 'claude-sonnet-4-20250514'`

---

## 🆓 Free Tier Limits

| Service | Free Tier |
|---------|-----------|
| GitHub Pages | Unlimited (public repos) |
| Netlify | 100GB bandwidth/month |
| Vercel | 100GB bandwidth/month |
| Anthropic API | $5 free credit |

---

Built with ❤️ for Indian travellers
