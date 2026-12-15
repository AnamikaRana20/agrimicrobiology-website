# How to Make GitHub Repository + Connect to Netlify (5 Minutes)

## STEP 1 - Create GitHub Account (if not have)
Go to github.com > Sign up with your email

## STEP 2 - Create New Repository
1. github.com > Top right + > New repository
2. Repository name: agrimicrobiology-website  (or agrimicrobiohub)
3. Description: Agri Microbiology Student Platform - Learn, Research, Innovate, Grow
4. Select: Public
5. Tick: Add a README file
6. Click: Create repository

## STEP 3 - Upload These Files
1. In your new repo > Click: Add file > Upload files
2. Drag ALL files from this ZIP folder: index.html, styles.css, script.js, netlify.toml, blog/ folder, README.md
3. Click: Commit changes

OR using Git (if you know):
git clone https://github.com/YOUR-USERNAME/agrimicrobiology-website.git
copy files inside, then:
git add .
git commit -m "Launch Agri Microbiology Website"
git push

## STEP 4 - Connect Netlify to GitHub (Auto-Update)
1. Go to app.netlify.com > Add new site > Import an existing project
2. Choose: GitHub > Authorize Netlify > Select your repo: agrimicrobiology-website
3. Build settings:
   - Branch: main
   - Build command: (leave EMPTY)
   - Publish directory: .  (dot)
4. Click: Deploy site
5. Your site is LIVE: https://your-site-name.netlify.app

## STEP 5 - Your Current Netlify Site
Your current site is: https://6b1e53a3e9870902ae918246--mellow-malasada-538315.netlify.app/
To connect THAT site to GitHub instead of making new:
Netlify Dashboard > Your Site > Site settings > Build & deploy > Link repository > Choose GitHub repo

## AFTER THIS - How Updates Work
- Edit any file on GitHub (e.g. add new blog in blog/ folder)
- Click Commit
- Netlify AUTOMATICALLY rebuilds in 30 seconds
- Your website updates - no need to drag-drop again!

## Add Custom Domain Later
Netlify > Domain settings > Add a domain > agrimicrobiohub.com
Buy domain from GoDaddy/Hostinger in YOUR name.
