# Parklane Baker's & Sweets — Website

Official website for **Parklane Baker's & Sweets**, Subash Road, Anantapur, Andhra Pradesh.

---

## 🚀 Deploy to Vercel — Step by Step

### Method 1: GitHub + Vercel (Recommended)

#### Step 1 — Install Git (if not installed)
Download from https://git-scm.com/download/win and install.

#### Step 2 — Create a GitHub account
Go to https://github.com and sign up (free).

#### Step 3 — Create a new GitHub repository
1. Click the **+** button → **New repository**
2. Name it: `parklane-bakers`
3. Set to **Public**
4. Click **Create repository**

#### Step 4 — Push this project to GitHub
Open your terminal / command prompt inside this folder and run:

```bash
git init
git add .
git commit -m "Initial commit — Parklane Bakers website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/parklane-bakers.git
git push -u origin main
```
> Replace `YOUR_USERNAME` with your GitHub username.

#### Step 5 — Deploy on Vercel
1. Go to https://vercel.com and sign up with GitHub
2. Click **Add New → Project**
3. Import the `parklane-bakers` repository
4. Vercel auto-detects the settings (no changes needed)
5. Click **Deploy**

✅ Your site will be live at: `https://parklane-bakers.vercel.app`

---

### Method 2: Vercel CLI (Faster for developers)

```bash
# Install Vercel CLI
npm install -g vercel

# Inside this project folder, run:
vercel

# Follow the prompts:
# - Link to existing project? → No
# - Project name → parklane-bakers
# - Directory → ./
# - Override settings? → No

# For production deploy:
vercel --prod
```

---

### Method 3: Drag & Drop (Easiest — no code needed)

1. Go to https://vercel.com → Sign up
2. On the dashboard, look for **"Deploy without Git"** or drag-and-drop area
3. Drag this entire project folder into Vercel
4. Click Deploy — done in 30 seconds ✅

---

## 🌐 Custom Domain (Optional)

After deploying, to use a custom domain like `parklanebakers.com`:

1. Buy the domain from GoDaddy / Hostinger (₹800–₹1,000/year)
2. In Vercel dashboard → Your project → **Settings → Domains**
3. Add your custom domain
4. Vercel gives you DNS records to paste into GoDaddy/Hostinger
5. Wait 10–30 minutes — site goes live on your domain

---

## 📁 Project Structure

```
parklane-bakers/
├── index.html       ← Main website (single page)
├── vercel.json      ← Vercel deployment config
├── package.json     ← Project metadata
├── .gitignore       ← Files to ignore in Git
└── README.md        ← This file
```

---

## ✏️ How to Update Content

All content is inside `index.html`. Open it in VS Code and:

| What to Change | Where to Find It |
|---|---|
| Phone number | Search `77806 83283` |
| Address | Search `Adimurthy Nagar` |
| Prices | Search the item name |
| Hours | Search `9:30 AM` |
| Zomato link | Search `zomato.com` |
| Swiggy link | Search `swiggy.com` |

After editing, push to GitHub and Vercel auto-redeploys in ~10 seconds.

---

## 📞 Business Info

- **Business:** Parklane Baker's & Sweets
- **Address:** 15, Adimurthy Nagar, Gulzarpet, Subash Road, Anantapur – 515001
- **Phone:** +91 77806 83283
- **Hours:** 9:30 AM – 9:30 PM · Daily
- **Rating:** 3.9 ★ · 1,913 Google Reviews
