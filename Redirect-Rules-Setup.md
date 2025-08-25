==================================================
LCHS Red Cross Club — Redirect Rules Setup (Cloudflare)
==================================================

Purpose
-------
Redirect Rules ensure that visitors always land on the secure `www` version of the site.
This prevents confusion and enforces best practices for security and consistency.

Domain: lchsredcross.org
Custom Domain: www.lchsredcross.org

--------------------------------------------------
Step 1 — Log Into Cloudflare
--------------------------------------------------
1. Go to https://dash.cloudflare.com
2. Select the domain `lchsredcross.org`.
3. In the left sidebar, click **Rules → Redirect Rules**.

--------------------------------------------------
Step 2 — Add Redirect from Root to WWW
--------------------------------------------------
1. Click **Create Rule** or select the template **Redirect from root to WWW**.
2. Configure the rule as follows:
   - If **hostname equals** `lchsredcross.org`
   - Then **Forwarding URL (301 Permanent Redirect)** → Destination:
     https://www.lchsredcross.org/$1

3. Save and Deploy.

Purpose: Ensures all requests to `lchsredcross.org` redirect to `www.lchsredcross.org`.

--------------------------------------------------
Step 3 — Add Redirect from HTTP to HTTPS
--------------------------------------------------
1. Create a second rule using the **Redirect from HTTP to HTTPS** template.
2. Configure the rule as follows:
   - If protocol = HTTP
   - Then **Forwarding URL (301 Permanent Redirect)** → Destination:
     https://{hostname}{uri}

3. Save and Deploy.

Purpose: Ensures all traffic uses HTTPS (secure lock 🔒).

--------------------------------------------------
Step 4 — Test Redirects
--------------------------------------------------
After rules are active, test in a browser:

- http://lchsredcross.org → https://www.lchsredcross.org
- http://www.lchsredcross.org → https://www.lchsredcross.org
- https://lchsredcross.org/events → https://www.lchsredcross.org/events

--------------------------------------------------
Notes
--------------------------------------------------
• Use **301 Permanent Redirect** (not 302) so browsers remember the redirect.
• Always keep these two rules enabled for security and consistency.
• Redirect rules are processed in order. Place the "Root → WWW" rule above others if needed.

End of Guide
