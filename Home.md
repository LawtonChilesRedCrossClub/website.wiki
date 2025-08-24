==================================================
GitHub Wiki Pages for LCHS Red Cross Club Website
==================================================

This file contains three ready-to-paste pages for your repo Wiki:
- Home (main wiki page)
- _Sidebar (persistent navigation)
- Domain-Renewal-Reminder (critical renewal date page)

--------------------------------------------------
🏠 Home (Wiki homepage)
--------------------------------------------------
# LCHS Red Cross Club — Website Wiki

Welcome! This wiki is the **playbook** for maintaining the club website.

---

## 🔗 Quick Links
- Live Site: https://<org>.github.io/website/  (or https://www.lchsredcross.org)
- Repo: https://github.com/<org>/website
- Onboarding Guide (README): (in repo root)
- Domain Management Guide: (in repo root)

---

## ✅ Getting Started (New Web Team Member)
1. Get added to the **organization** and **Web Team** (Org → People).
2. Clone repo or use the GitHub web editor.
3. Run local preview:
   ```bash
   python -m http.server 8000
   ```
   Open http://localhost:8000
4. Create a branch, make changes, open a **Pull Request**.
5. Another Web Team member reviews → merge to `main`.

---

## 🛠 Common Tasks
- **Update Officers** → `/content/officers.html`
- **Add Events/Announcements** → `/content/events.html`, upload flyers to `/assets/docs/`
- **New Page** → copy an existing `.html`, link from nav
- **Images** → put in `/assets/img/` (lowercase names, hyphens)

---

## 🌐 GitHub Pages (Publishing)
- Repo → **Settings → Pages**
  - Source: **Deploy from a branch**
  - Branch: **main**, Folder: **/** (root)
- Deploys automatically ~2 minutes after merging to `main`.

If CSS/JS don’t load:
- Use **relative paths** (`css/style.css`, not `/css/style.css`)
- Check **filename case** (case-sensitive hosting)

---

## 🧾 Domain Status
- Current domain: `www.lchsredcross.org`
- Registrar: **Cloudflare** (or Porkbun)
- Account email: **lchsredcrossclub@gmail.com**
- **Next renewal due:** _(see “Domain Renewal Reminder” page)_

> Full instructions in **Domain Management Guide** (in repo).

---

## 🗓 Yearly Checklist
- [ ] Update officer list + meeting times
- [ ] Add new Web Team members, remove graduates
- [ ] Verify domain + HTTPS
- [ ] Record the **next renewal date** in “Domain Renewal Reminder”
- [ ] Confirm club Gmail access works

---

## 🆘 Troubleshooting
- **404 page**: ensure `index.html` in repo root and Pages is enabled
- **Old content**: hard refresh (Ctrl+F5 / Cmd+Shift+R)
- **Broken images**: check exact filenames + paths
- **Rollback mistake**: Revert the PR or restore previous file version

---

## 👥 Contacts
- Club email: **lchsredcrossclub@gmail.com**
- Org Owners: President + one trusted officer/advisor
- Faculty Advisor: _name • email_

