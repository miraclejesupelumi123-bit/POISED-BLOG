# Poised Blog — Complete Setup Guide

## Folder Structure
```
poised-blog/
├── index.html              ← Homepage
├── about.html              ← About page
├── netlify.toml            ← Netlify config
├── README.md               ← This guide
├── images/                 ← Drop your photos here
├── admin/
│   ├── index.html          ← CMS login page
│   └── config.yml          ← CMS settings
└── posts/
    ├── first-entry.html
    ├── heels-guide.html
    └── dressing-with-intention.html
```

---

## STEP 1: Replace Your Details
Before going live, open each HTML file and replace:
- `YOURHANDLE` → your username on each platform
- `YOURNUMBER` → your WhatsApp number e.g. `2348012345678`

Your WhatsApp link: `https://wa.me/2348012345678`

---

## STEP 2: Upload to GitHub
1. Go to github.com and create an account
2. Click New → name it `poised-blog` → set to Public → Create repository
3. Click Add file → Upload files
4. Select ALL files and folders inside this folder
5. Click Commit changes

---

## STEP 3: Deploy on Netlify
1. Go to netlify.com and log in
2. Click Add new site → Import from GitHub
3. Select your poised-blog repository
4. Leave all build settings blank
5. Click Deploy site
6. Go to Site Settings → General → Site name → change to `poised-journal`
7. Your blog is live at poised-journal.netlify.app

---

## STEP 4: Enable the CMS (write posts without coding)
1. In Netlify → Site Settings → Identity → Enable Identity
2. Set Registration to Invite only
3. Scroll to Git Gateway → Enable Git Gateway
4. Go to Identity tab → Invite users → enter your email
5. Check your email and accept the invite
6. Set your password

To write a new post: go to poised-journal.netlify.app/admin

---

## STEP 5: Adding Photos to Posts
Drop your image into the images/ folder.
In your post, add this where you want the photo:
```
<img src="../images/your-photo.jpg" alt="description" class="post-image">
<p class="image-caption">Your caption here</p>
```

---

## Adding New Posts (Without CMS)
1. Duplicate any post file in posts/ folder
2. Rename it e.g. posts/new-post.html
3. Edit the title, meta, and body content
4. Open index.html and add a new card in the posts-grid section
5. Upload updated files to GitHub — Netlify auto-publishes

---

## Content Ideas
- Building a capsule wardrobe on a Lagos budget
- How to spot quality fabric before buying
- Styling for Lagos heat — practical and elegant
- What confidence actually looks like beyond clothes
- A KAIN feature framed as a styling story, not an ad
