# ✅ Domain & Site Verification Master Checklist

This page ensures that after setup, renewal, or changes to DNS,
the website is correctly configured with DNS, HTTPS, and DNSSEC enabled.

**Domain:** lchsredcross.org  
**Custom Domain:** www.lchsredcross.org  

---

## Step 1 — Verify DNS Records
- [ ] In Cloudflare → DNS:  
  - CNAME: `www → lawtonchilesredcrossclub.github.io`  
  - A records (root):  
    • `@ → 185.199.108.153`  
    • `@ → 185.199.109.153`  
    • `@ → 185.199.110.153`  
    • `@ → 185.199.111.153`  

- [ ] Use [DNS Checker](https://dnschecker.org) to confirm:  
  - `www.lchsredcross.org` → CNAME → `lawtonchilesredcrossclub.github.io`  
  - `lchsredcross.org` → resolves to GitHub IPs above  

📖 If propagation is slow or results are inconsistent, read the [🌍 DNS Propagation Guide](DNS-Propagation-Guide) to understand why and what to do.

---

## Step 2 — Verify HTTPS & GitHub Pages
- [ ] GitHub Repo → Settings → Pages → Custom Domain = `www.lchsredcross.org`  
- [ ] "Enforce HTTPS" is checked in GitHub Pages settings  
- [ ] Visit [https://www.lchsredcross.org](https://www.lchsredcross.org) → page loads with lock icon (🔒)  
- [ ] Visit [https://lchsredcross.org](https://lchsredcross.org) → redirects to `https://www.lchsredcross.org`  

---

## Step 3 — Verify DNSSEC
- [ ] In Cloudflare → DNS → DNSSEC shows "Enabled"  
- [ ] In Porkbun → Domain Management → DNSSEC → DS record saved  
- [ ] Run test at [DNSViz](https://dnsviz.net) → enter `lchsredcross.org`  
  - Confirm chain of trust is valid (green)  

---

## Step 4 — Device Testing
- [ ] Test site on desktop browser (Chrome/Firefox/Edge)  
- [ ] Test site on mobile browser (Safari/Chrome)  
- [ ] Verify navigation links and images load correctly  

---

## Step 5 — Documentation
- [ ] Update **Domain Renewal Reminder Wiki page** with:  
  - Date DNSSEC verified  
  - Date HTTPS verified  
  - Notes on any changes made  
- [ ] Save screenshots or notes for future Web Team reference  

---

## 🚑 GitHub Pages Custom Domain Troubleshooting
If GitHub shows **“DNS Check in Progress”** or **HTTPS unavailable** for more than 24 hours:  

1. **Check Cloudflare DNS**
   - Ensure CNAME `www` → `lawtonchilesredcrossclub.github.io` exists.  
   - Ensure root (`@`) A records → 185.199.108.153 / 109 / 110 / 111.  
   - All records should be **orange cloud (proxied)**.  

2. **Check Cloudflare SSL/TLS Settings**
   - SSL/TLS encryption mode = **Full**.  
   - Enable **Always Use HTTPS**.  
   - Enable **Automatic HTTPS Rewrites**.  

3. **Reset GitHub Custom Domain**
   - Repo → Settings → Pages → Remove custom domain.  
   - Re-add `www.lchsredcross.org`.  
   - Save → GitHub re-triggers DNS check.  

4. **Wait for Certificate**
   - GitHub may take up to **24 hours** to issue HTTPS certificate.  
   - Once available, check **Enforce HTTPS** in GitHub Pages.  

5. **Still failing?**
   - Test with [DNS Checker](https://dnschecker.org).  
   - Read the [🌍 DNS Propagation Guide](DNS-Propagation-Guide) to confirm whether it’s just a delay.  
   - Open a GitHub Pages support ticket if DNS records are correct but verification fails.  

---

## 🔒 Final HTTPS Setup (Cloudflare + GitHub)
Before finishing verification, check both Cloudflare and GitHub settings:  

### In Cloudflare  
- [ ] SSL/TLS → Encryption mode = **Full**  
- [ ] **Always Use HTTPS** = ON  
- [ ] **Automatic HTTPS Rewrites** = ON  

### In GitHub Pages  
- [ ] Repo → Settings → Pages → Custom Domain = `www.lchsredcross.org`  
- [ ] **Enforce HTTPS** = checked  
- [ ] Visit `https://www.lchsredcross.org` and confirm green lock (🔒)  

✅ With both sides configured, your site is fully HTTPS-secured.  

---

✅ Once all steps pass, your site will be live, secure, and using HTTPS.
