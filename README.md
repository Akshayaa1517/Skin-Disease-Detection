# Skin Lesion K-means Demo (static site)

Browser-only demo: upload a skin image and K-means clustering segments the lesion.
No backend, no build step, images never leave the browser.
Educational use only - not a medical device.

## Deploy to Vercel

### Option A: drag-and-drop / CLI (fastest)
    npm i -g vercel
    cd skin-kmeans-vercel
    vercel          # preview
    vercel --prod   # production

When asked: framework = "Other", build command = empty, output directory = `./` (or leave defaults).

### Option B: via GitHub
1. Push this folder to a GitHub repo.
2. vercel.com -> Add New -> Project -> import the repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Deploy.

## Local preview
    npx serve .
