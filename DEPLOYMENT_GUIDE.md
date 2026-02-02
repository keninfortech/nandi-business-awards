# Free Hosting Deployment Guide
## Nandi Business Awards 2026 - Static Website

This guide shows you how to deploy your awards website on **FREE** hosting platforms.

## 📦 What's Included

Your static website includes:
- ✅ Homepage with all information
- ✅ 10 Award categories
- ✅ Nomination form (via Formspree or Google Forms)
- ✅ Voting system (demo with localStorage)
- ✅ Live results page
- ✅ Mobile responsive design
- ✅ Professional appearance

## 🌐 Best FREE Hosting Options

### Option 1: GitHub Pages (RECOMMENDED) ⭐
**Best for:** Complete control, custom domain support, professional

**Steps:**
1. Create GitHub account at https://github.com
2. Create new repository named: `nandi-awards`
3. Upload all files from `awards_static_site` folder
4. Go to Settings → Pages
5. Select branch: `main`, folder: `/` (root)
6. Click Save
7. Your site will be live at: `https://yourusername.github.io/nandi-awards`

**Pros:**
- Completely free forever
- Custom domain support (free)
- Fast and reliable
- Version control included
- No ads

**Cons:**
- Requires learning basic Git (optional - can use web interface)

### Option 2: Netlify ⭐
**Best for:** Easiest deployment, form handling

**Steps:**
1. Go to https://www.netlify.com
2. Sign up (free account)
3. Click "Add new site" → "Deploy manually"
4. Drag and drop your `awards_static_site` folder
5. Site goes live instantly!
6. Custom domain: Site settings → Domain management

**Pros:**
- Easiest to use (drag & drop)
- Free form submissions (100/month)
- Automatic HTTPS
- Custom domain support
- No ads

**Cons:**
- Limited to 100 form submissions/month on free plan

### Option 3: Vercel
**Best for:** Fast deployment, great performance

**Steps:**
1. Go to https://vercel.com
2. Sign up with GitHub/GitLab/Bitbucket
3. Click "Add New Project"
4. Import your GitHub repository
5. Deploy with one click

**Pros:**
- Very fast
- Automatic deployments from Git
- Custom domain support
- No ads

### Option 4: Google Firebase Hosting
**Best for:** Google ecosystem integration

**Steps:**
1. Go to https://firebase.google.com
2. Create project
3. Enable Hosting
4. Install Firebase CLI: `npm install -g firebase-tools`
5. Run: `firebase init hosting`
6. Deploy: `firebase deploy`

**Pros:**
- Google infrastructure
- Fast worldwide
- Custom domain
- Good integration with other Google services

### Option 5: Render
**Best for:** Modern alternative

**Steps:**
1. Go to https://render.com
2. Sign up (free account)
3. Click "New Static Site"
4. Connect repository or upload
5. Deploy

## 🔧 Setup Steps (Detailed)

### 1. Prepare Your Files

Before deploying, you need to configure forms:

#### A. Using Google Forms (Easiest)

1. **Create Nomination Form:**
   - Go to https://forms.google.com
   - Create form with fields from `index.html`
   - Get shareable link
   - In `index.html`, find this line:
     ```html
     <a href="https://docs.google.com/forms/d/e/YOUR_FORM_ID/viewform"
     ```
   - Replace `YOUR_FORM_ID` with your form ID

2. **Create Voting Forms:**
   - Create one Google Form per category
   - Add vote buttons linking to each form
   - Or use the embedded voting system (demo mode)

#### B. Using Formspree (Best for embedded forms)

1. Go to https://formspree.io
2. Sign up (free: 50 submissions/month)
3. Create new form
4. Get your form endpoint
5. In `index.html`, find:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID"
   ```
6. Replace `YOUR_FORM_ID` with your Formspree ID

#### C. Using Netlify Forms (If using Netlify)

1. Add `netlify` attribute to your form:
   ```html
   <form netlify name="nomination">
   ```
2. That's it! Netlify handles the rest
3. View submissions in Netlify dashboard

### 2. Deploy to GitHub Pages (Detailed)

**Step-by-Step:**

1. **Create Account**
   - Go to https://github.com
   - Sign up for free account

2. **Create Repository**
   - Click green "New" button
   - Repository name: `nandi-awards`
   - Public repository
   - Click "Create repository"

3. **Upload Files**
   - Click "Upload files"
   - Drag all files from `awards_static_site` folder
   - Commit changes

4. **Enable Pages**
   - Go to Settings (top menu)
   - Scroll to "Pages" (left sidebar)
   - Source: Deploy from branch
   - Branch: main, folder: / (root)
   - Click Save

5. **Wait 2-3 minutes**
   - Your site will be at: `https://YOUR_USERNAME.github.io/nandi-awards`

6. **Custom Domain (Optional)**
   - Buy domain from Namecheap, Cloudflare, etc.
   - In GitHub Pages settings, add custom domain
   - Update DNS records:
     ```
     Type: A
     Name: @
     Value: 185.199.108.153
     
     Type: CNAME
     Name: www
     Value: YOUR_USERNAME.github.io
     ```

### 3. Deploy to Netlify (Detailed)

**Step-by-Step:**

1. **Create Account**
   - Go to https://www.netlify.com
   - Click "Sign up"
   - Use email or GitHub

2. **Deploy Site**
   - Click "Add new site"
   - Choose "Deploy manually"
   - Drag your `awards_static_site` folder
   - Wait 30 seconds
   - Site is live!

3. **Configure Forms**
   - Add `netlify` to form tags
   - View submissions: Site dashboard → Forms

4. **Custom Domain**
   - Site settings → Domain management
   - Add custom domain
   - Follow DNS instructions

## 🎨 Customization

### Change Colors
Edit `css/style.css`:
```css
:root {
    --primary-green: #YOUR_COLOR;  /* Main green */
    --dark-green: #YOUR_COLOR;     /* Darker shade */
}
```

### Add Logo
1. Add your logo file to `images/` folder
2. In `index.html`, add:
```html
<img src="images/logo.png" alt="KNCCI Logo" height="50">
```

### Update Contact Info
In `index.html`, search for:
- `0726115766`
- `0707799684`
- `nandi@kenyachamber.or.ke`

Replace with your details.

## 📊 Real Voting System (Production)

The current demo uses browser localStorage. For production:

### Option A: Google Forms + Manual Counting
**Free, requires manual work**

1. Create voting forms in Google Forms
2. Set "Limit to 1 response" per email
3. View responses in Google Sheets
4. Count votes manually
5. Update results page manually

### Option B: Formspree + Spreadsheet
**$10/month for unlimited**

1. Upgrade Formspree to paid plan
2. Forms submit to Formspree
3. Connect to Google Sheets (via Zapier)
4. Count votes automatically

### Option C: Add Backend (More Complex)
**Free but technical**

Use services like:
- **Firebase** (Google's database)
- **Supabase** (PostgreSQL database)
- **Airtable** (spreadsheet database)

Would require:
- Learning some JavaScript
- API integration
- About 4-6 hours of work

## 💰 Cost Summary

| Platform | Hosting | Forms | Custom Domain | Total |
|----------|---------|-------|---------------|-------|
| **GitHub Pages + Google Forms** | FREE | FREE | $10-15/year | $10-15/year |
| **Netlify + Netlify Forms** | FREE | FREE (100/mo) | FREE | FREE |
| **Netlify + Formspree Pro** | FREE | $10/month | FREE | $120/year |

## ✅ Pre-Deployment Checklist

Before going live:

- [ ] Configure form submissions (Google Forms or Formspree)
- [ ] Test nomination form
- [ ] Test voting on mobile
- [ ] Update contact information
- [ ] Add your logo (optional)
- [ ] Test all links
- [ ] Check mobile responsiveness
- [ ] Spell-check all content
- [ ] Set up email notifications
- [ ] Prepare payment tracking system

## 🚀 Going Live

1. **Deploy website**
2. **Test thoroughly**
3. **Share links:**
   - Social media
   - Email
   - WhatsApp groups
   - Physical flyers with QR codes

4. **Monitor:**
   - Check form submissions daily
   - Respond to queries promptly
   - Update results regularly

## 📱 QR Code

Generate QR code for your site:
- Visit: https://www.qr-code-generator.com
- Enter your site URL
- Download QR code
- Add to posters, flyers, banners

## 🆘 Troubleshooting

**Issue: Forms not submitting**
- Check form action URL
- Verify Formspree/Google Forms ID
- Test in incognito mode

**Issue: Site not updating**
- Clear browser cache (Ctrl+F5)
- Wait 5 minutes for deployment
- Check GitHub Actions/Netlify logs

**Issue: Voting not working**
- Demo version uses localStorage
- Switch to Google Forms for production
- Or set up proper backend

**Issue: Mobile not responsive**
- Check Bootstrap is loading
- Test on real device
- Validate HTML

## 📧 Get Help

**Technical Issues:**
- GitHub Pages: https://docs.github.com/pages
- Netlify: https://docs.netlify.com
- Formspree: https://help.formspree.io

**KNCCI Support:**
- Email: nandi@kenyachamber.or.ke
- Phone: 0726115766 / 0707799684

## 🎯 Recommended Setup

For **Nandi Business Awards**, I recommend:

1. **Hosting:** GitHub Pages (free, reliable)
2. **Forms:** Google Forms (free, simple)
3. **Domain:** Buy from Namecheap ($10/year)
4. **Voting:** Google Forms with manual counting
5. **Payment Tracking:** Google Sheets

**Total Cost:** $10/year (just the domain)
**Setup Time:** 2-3 hours
**Maintenance:** 30 minutes/day during event

---

## Next Steps

1. ✅ Choose hosting platform (GitHub Pages recommended)
2. ✅ Set up Google Forms for nominations
3. ✅ Deploy website
4. ✅ Test everything
5. ✅ Share with community!

**Good luck with the Nandi Business Awards 2026!** 🏆
