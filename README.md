# Creator AI Studio - Vercel Deployment

## Quick Deploy

### 1. Copy your existing frontend code
Copy your `src/` folder contents (App.tsx, components, etc.) into this project's `src/` folder.

### 2. Install dependencies
```bash
npm install
```

### 3. Set environment variable
Create `.env.local` for local testing:
```
GEMINI_API_KEY=your_gemini_api_key_here
```

### 4. Deploy to Vercel

**Option A: Vercel CLI**
```bash
npm i -g vercel
vercel --prod
```

**Option B: GitHub Integration (Recommended)**
1. Push this code to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → New Project
3. Import your GitHub repo
4. Add Environment Variable: `GEMINI_API_KEY`
5. Deploy

## Important Notes

- `vercel.json` uses `rewrites` (NOT `builds`) - this is critical for API routes to work
- API functions are auto-detected from `/api/*.ts` files
- `youtube-transcript` package is NOT used (doesn't work in serverless) - replaced with Gemini fallback
- All API endpoints return proper JSON with CORS headers

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/youtube-transcript` | POST | Fetch/generate video transcript |
| `/api/translate` | POST | Translate & rewrite script |
| `/api/generate-image` | POST | Generate AI image |
| `/api/generate-voice` | POST | Generate AI voiceover |
| `/api/rewrite-script` | POST | Rewrite script with tone |

## Troubleshooting

**"Unexpected token... is not valid JSON" error:**
- Check Vercel Dashboard → Functions tab
- Make sure `/api/rewrite-script` appears in the list
- If not, check that `vercel.json` does NOT have `builds` property

**"GEMINI_API_KEY not configured" error:**
- Go to Vercel Dashboard → Project Settings → Environment Variables
- Add `GEMINI_API_KEY`
- Redeploy
