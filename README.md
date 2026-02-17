# Bracket Matrix API - Vercel Deployment

This is a simple serverless API that fetches NCAA tournament rankings from Bracket Matrix.

## Quick Deploy to Vercel

### Option 1: Vercel Website (Easiest)
1. Go to https://vercel.com and sign up (free)
2. Click "Add New Project"
3. Click "Import Git Repository" → Skip (we'll upload directly)
4. OR: Drag and drop this entire folder into the Vercel dashboard
5. Click "Deploy"
6. Done! Your API URL will be: `https://your-project-name.vercel.app/api/bracket-matrix`

### Option 2: Vercel CLI
```bash
npm i -g vercel
cd bracket-matrix-api
vercel deploy
```

## After Deployment

1. Copy your API URL (e.g., `https://bracket-matrix-api.vercel.app/api/bracket-matrix`)
2. Open `bracket_simulator_v3.html` in a text editor
3. Find the line with `const proxyUrl = 'https://api.allorigins.win/raw?url='`
4. Replace the entire `syncFromBracketMatrix` function's fetch line with:
   ```javascript
   const response = await fetch('https://YOUR-PROJECT.vercel.app/api/bracket-matrix');
   const data = await response.json();
   const html = data.data; // This is now JSON, not HTML
   ```

## Testing Your API

Visit: `https://your-project-name.vercel.app/api/bracket-matrix`

You should see JSON like:
```json
{
  "success": true,
  "count": 68,
  "data": [
    {"name": "Duke", "seed": 1},
    {"name": "UNC", "seed": 2},
    ...
  ],
  "timestamp": "2026-02-17T18:30:00.000Z"
}
```

## Cost

100% FREE on Vercel's hobby plan (unlimited for personal use)

## Maintenance

If Bracket Matrix changes their website structure, you may need to update the parsing logic in `api/bracket-matrix.js`.
