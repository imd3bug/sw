# TikTok Booster - Vercel Deployment

Simple TikTok engagement booster using JustAnotherPanel API.

## Structure
```
tiktok-booster-vercel/
├── index.html          # Frontend UI
├── api/
│   └── boost.js       # Serverless API endpoint
└── vercel.json        # Vercel config
```

## Deploy to Vercel

### Option 1: Vercel CLI (Fastest)
```bash
npm i -g vercel
cd tiktok-booster-vercel
vercel
```

### Option 2: GitHub + Vercel Dashboard
1. Push this folder to a GitHub repo
2. Go to https://vercel.com
3. Click "Import Project"
4. Select your repo
5. Click "Deploy"

## How It Works

- **Frontend**: Clean dark UI with TikTok URL input and quantity controls
- **Backend**: Serverless function at `/api/boost` proxies requests to JustAnotherPanel
- **API Key**: Hard-coded in `api/boost.js` (hidden from users)
- **Service IDs**: 
  - Likes: 10027
  - Saves: 54

## Features

✅ No CORS issues (backend proxy)
✅ API key hidden from frontend
✅ Clean, modern UI
✅ Supports TikTok URLs or Post IDs
✅ Input validation
✅ Real-time status updates
✅ Order ID tracking

## Local Development

No build needed - just serve the files:
```bash
vercel dev
```

Then open http://localhost:3000
