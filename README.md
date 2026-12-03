# Brew Café: ready for Vercel

This folder is the finished website. Vercel serves it as-is, with no build step.

## Deploy (pick one)

**Vercel CLI**
    npm i -g vercel
    cd brew-vercel
    vercel --prod

**GitHub + Vercel dashboard**
1. Push this folder's contents (index.html and vercel.json at the top of the repo) to a new GitHub repo.
2. vercel.com → Add New → Project → import the repo.
3. Framework Preset: Other. Leave Build Command and Output Directory empty. Click Deploy.
