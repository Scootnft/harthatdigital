# Hardhat Digital - Setup Guide

## Quick Deploy

1. **Deploy to Netlify** (easiest):
   - Go to [app.netlify.com/drop](https://app.netlify.com/drop)
   - Drag the `index.html` file onto the page
   - Done! You'll get a URL like `random-name.netlify.app`
   - You can set a custom domain later

---

## Stripe Payment Setup

### Step 1: Create Stripe Account
1. Go to [stripe.com](https://stripe.com) and sign up
2. Complete business verification (takes ~10 mins)

### Step 2: Get Your API Keys
1. Go to [dashboard.stripe.com/apikeys](https://dashboard.stripe.com/apikeys)
2. Copy your **Publishable key** (starts with `pk_test_` or `pk_live_`)

### Step 3: Add Key to Website
Open `index.html` and find this line (near the bottom):
```javascript
const STRIPE_PUBLISHABLE_KEY = 'pk_test_YOUR_PUBLISHABLE_KEY_HERE';
```
Replace with your actual key:
```javascript
const STRIPE_PUBLISHABLE_KEY = 'pk_live_abc123xyz...';
```

### Step 4: Set Up Payment Processing (Server Required)

The current setup shows the payment form but needs a server to actually process payments. You have two options:

#### Option A: Stripe Payment Links (Easiest - No Code)
1. In Stripe Dashboard, go to **Payment Links**
2. Create a link for each service/price
3. Replace the payment form with buttons linking to your payment links

Example:
```html
<a href="https://buy.stripe.com/your-link" class="btn btn-primary">Pay $500 - Website Setup</a>
```

#### Option B: Full Integration (Requires Server)
You'll need a simple server (Node.js, Python, etc.) to:
1. Create PaymentIntents
2. Handle webhooks for successful payments

Basic Node.js server example:
```javascript
// server.js
const express = require('express');
const stripe = require('stripe')('sk_live_YOUR_SECRET_KEY');
const app = express();

app.use(express.json());

app.post('/create-payment-intent', async (req, res) => {
  const { amount } = req.body;
  
  const paymentIntent = await stripe.paymentIntents.create({
    amount: amount * 100, // Stripe uses cents
    currency: 'usd',
  });
  
  res.json({ clientSecret: paymentIntent.client_secret });
});

app.listen(3000);
```

---

## Contact Form Setup

The contact form currently logs to console. Options to make it work:

### Option A: Netlify Forms (Free, if hosted on Netlify)
Add `netlify` attribute to form:
```html
<form class="contact-form" id="contact-form" netlify>
```
That's it! Submissions go to your Netlify dashboard.

### Option B: Formspree (Free tier available)
1. Sign up at [formspree.io](https://formspree.io)
2. Create a form, get your endpoint
3. Update form action:
```html
<form class="contact-form" action="https://formspree.io/f/YOUR_ID" method="POST">
```

### Option C: EmailJS (Send directly from browser)
1. Sign up at [emailjs.com](https://emailjs.com)
2. Add their SDK and configure
3. Form submissions email you directly

---

## Customization Checklist

Before going live, update these:

- [ ] Phone number: `(123) 456-7890` → Your real number
- [ ] Email: `hello@hardhatdigital.com` → Your real email
- [ ] Stats (50+ sites, etc.) → Your actual numbers
- [ ] Portfolio items → Add real screenshots/links
- [ ] About section → Your actual story
- [ ] Add real project images to portfolio section
- [ ] Set up custom domain

---

## Custom Domain Setup (Netlify)

1. Buy domain from Namecheap, Google Domains, etc.
2. In Netlify: **Site settings** → **Domain management** → **Add custom domain**
3. Follow DNS instructions (usually add CNAME or A record)
4. Enable HTTPS (automatic with Netlify)

Suggested domain: `hardhatdigital.com`

---

## File Structure

```
hardhat-digital/
├── index.html      # Main website (everything in one file)
└── SETUP.md        # This file
```

The site is a single HTML file with embedded CSS and JavaScript for simplicity. No build tools needed.

---

## Need Help?

Common issues:
- **Stripe card element not showing**: Check that publishable key is correct
- **Form not submitting**: Check browser console for errors
- **Styles look wrong**: Clear browser cache (Cmd+Shift+R)
