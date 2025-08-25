# Domain Renewal Reminder (Porkbun + Cloudflare DNS)

**Domain:** www.lchsredcross.org  
**Registrar:** Porkbun (account email: lchsredcrossclub@gmail.com)  
**DNS:** Cloudflare (Free plan, linked to Porkbun via nameservers)  
**Cost:** ~$10.72/year (after ~$6.68 first year)  

---

## Next Renewal
- **Next renewal due:** 8/24/2025 (MM/DD/YYYY)

👉 Update this line every year after renewal.  
If auto-renew is turned off, add a reminder 30 days before expiration.  

---

## Renewal Steps (Quick)
1. Log in to Porkbun using **club Gmail**.  
2. Go to **Domain Management → Billing**.  
3. Ensure auto-renew is enabled OR manually renew before due date.  
4. Verify that DNSSEC and nameservers (Cloudflare) remain correct.  
5. Confirm DNS records in Cloudflare:  
   - CNAME: `www → lawtonchilesredcrossclub.github.io`  
   - A records (root domain):  
     • @ → 185.199.108.153  
     • @ → 185.199.109.153  
     • @ → 185.199.110.153  
     • @ → 185.199.111.153  

⚠️ Always include **all four A records** — they provide redundancy and performance.  

6. Test the site at `https://www.lchsredcross.org` to confirm it still works.  

---

## If Something Breaks
- **Website not loading?**  
  - Confirm domain is still active in Porkbun.  
  - In Cloudflare DNS, check that CNAME and all 4 A records exist.  
  - Ensure `lchsredcross.org` redirects to `www.lchsredcross.org`.  

- **HTTPS not working?**  
  - Repo → Settings → Pages → confirm `www.lchsredcross.org` is set.  
  - Ensure **Enforce HTTPS** is checked.  

_Last updated:_ 8/24/2025 by Brandon
