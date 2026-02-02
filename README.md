# Nandi Business Awards 2026
## Static Website for Free Hosting

A professional, mobile-responsive awards website that can be deployed on **completely FREE** hosting platforms.

## 🌟 Features

- ✅ **Fully Responsive** - Works on desktop, tablet, and mobile
- ✅ **10 Award Categories** - Pre-configured and ready to use
- ✅ **Nomination System** - Form submission with multiple options
- ✅ **Voting System** - Demo included, Google Forms integration ready
- ✅ **Live Results** - Real-time vote counting
- ✅ **Professional Design** - Modern Bootstrap 5 interface
- ✅ **No Backend Required** - Pure HTML, CSS, JavaScript
- ✅ **FREE Hosting** - Deploy to GitHub Pages, Netlify, Vercel, etc.

## 📁 File Structure

```
awards_static_site/
├── index.html           # Main homepage
├── vote.html            # Voting page
├── results.html         # Live results page
├── thank-you.html       # Thank you page after nomination
├── css/
│   └── style.css        # Custom styles
├── js/
│   ├── main.js          # Main JavaScript & categories data
│   └── voting.js        # Voting functionality
└── DEPLOYMENT_GUIDE.md  # Detailed deployment instructions
```

## 🚀 Quick Start

### Option 1: GitHub Pages (Recommended)

1. Create GitHub account
2. Create repository named `nandi-awards`
3. Upload all files
4. Enable Pages in Settings
5. Done! Site live at `https://yourusername.github.io/nandi-awards`

### Option 2: Netlify (Easiest)

1. Go to netlify.com
2. Drag and drop the folder
3. Done! Site live instantly

### Option 3: Local Testing

```bash
# No installation needed - just open in browser
open index.html
```

Or use Python simple server:
```bash
cd awards_static_site
python -m http.server 8000
# Visit: http://localhost:8000
```

## ⚙️ Configuration

### 1. Set Up Forms

#### Using Google Forms (Free, Recommended)
1. Create form at forms.google.com
2. Get form link
3. Update `index.html` line 151:
   ```html
   <a href="YOUR_GOOGLE_FORM_LINK">
   ```

#### Using Formspree (Better UX)
1. Sign up at formspree.io (free: 50 submissions/month)
2. Get form ID
3. Update `index.html` line 163:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID">
   ```

### 2. Customize Branding

**Change Colors** - Edit `css/style.css`:
```css
:root {
    --primary-green: #1e7e34;  /* Your primary color */
    --dark-green: #0a4d1a;     /* Darker shade */
}
```

**Update Contact Info** - In `index.html`:
- Phone: `0726115766 / 0707799684`
- Email: `nandi@kenyachamber.or.ke`

### 3. Update Categories

Edit `js/main.js` to modify categories:
```javascript
const categories = [
    {
        id: 1,
        name: "Your Category Name",
        icon: "fa-rocket",
        description: "Category description",
        nominations: 0
    },
    // Add more...
];
```

## 📊 Voting System

### Demo Mode (Current)
- Uses browser localStorage
- Good for testing
- Votes stored locally only
- Not suitable for production

### Production Mode (Recommended)

**Option A: Google Forms**
- Create separate form per category
- Set "Limit to 1 response"
- Free, simple, reliable
- Manual vote counting

**Option B: Backend Integration**
- Use Firebase, Supabase, or Airtable
- Real-time vote counting
- Automatic duplicate prevention
- Requires coding knowledge

## 💰 Hosting Costs

| Platform | Cost | Forms | Best For |
|----------|------|-------|----------|
| **GitHub Pages** | FREE | Use Google Forms (FREE) | Most reliable |
| **Netlify** | FREE | 100 free/month | Easiest |
| **Vercel** | FREE | Need external | Fast |
| **Firebase** | FREE | Can integrate | Google ecosystem |

**Total Cost: $0 - $15/year** (only if you want custom domain)

## 🎯 Recommended Setup

For Nandi Business Awards:

1. **Hosting:** GitHub Pages ✅
2. **Nominations:** Google Forms ✅
3. **Voting:** Google Forms (one per category) ✅
4. **Results:** Manual update or Google Sheets integration ✅
5. **Domain:** Optional ($10/year) ✅

**Total: FREE** (or $10/year with custom domain)

## 📱 Features

### Homepage
- Hero section with event info
- Important dates timeline
- All 10 award categories
- Nomination fees & payment details
- Contact information

### Nomination Form
- Full business information
- Contact details
- Nominator information
- KNCCI membership options
- Payment instructions

### Voting Page
- Category-based voting
- Business cards with descriptions
- Vote counts displayed
- One vote per email per category (in production)

### Results Page
- Live leaderboards
- Top 3 podium display
- Full rankings
- Total vote counts

## 🔒 Security

- No sensitive data stored
- Forms can use HTTPS
- Email validation
- Duplicate vote prevention (with proper backend)

## 📞 Support

**KNCCI Nandi Chapter**
- Phone: 0726115766 / 0707799684
- Email: nandi@kenyachamber.or.ke

## 📄 License

Created for KNCCI Nandi Chapter
© 2026 Nandi Business Awards

## 🙏 Credits

- Bootstrap 5 for UI framework
- Font Awesome for icons
- Google Forms for form handling (optional)
- Formspree for form backend (optional)

---

## Next Steps

1. Read `DEPLOYMENT_GUIDE.md` for detailed instructions
2. Choose hosting platform
3. Configure forms
4. Deploy!
5. Share with community

**Good luck with your awards! 🏆**
