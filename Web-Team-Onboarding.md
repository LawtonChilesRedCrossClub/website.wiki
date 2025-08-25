LCHS Red Cross Club Website — Web Team Onboarding
==================================================

Welcome to the Web Team 🎉  
This guide is your step-by-step manual for maintaining the club website.  
It’s designed to be *complete but easy to follow* — perfect for new members.

--------------------------------------------------
🌐 Live Site
--------------------------------------------------
- GitHub Pages (default): https://<org>.github.io/website/
- Custom Domain (if set up): https://www.lchsredcross.org

--------------------------------------------------
👥 Roles & Access
--------------------------------------------------
• Owners → Club President + one trusted officer/advisor (full control).  
• Web Team → Students maintaining the site (Write/Maintain access).  
• Members → Everyone else in the org (read-only).  

Add a new member:
1. Org → People → Invite member
2. Role = Member
3. Add them to the Web Team

At least 2 Owners should exist at all times.

--------------------------------------------------
📂 Repo Structure
--------------------------------------------------
/index.html        → Homepage  
/css/              → Stylesheets  
/js/               → Scripts  
/assets/img/       → Images  
/assets/docs/      → PDFs/flyers  
/content/          → Officers, events, announcements  
/README.md         → Main instructions  

--------------------------------------------------
🛠 How to Update the Website
--------------------------------------------------
1. Create a branch → example: `update-events-2025`  
2. Edit the relevant file(s):  
   - Officers → /content/officers.html  
   - Events → /content/events.html  
3. Preview locally:  
   ```
   python -m http.server 8000
   ```
   Open http://localhost:8000 in browser  
4. Commit with a clear message:  
   "Update officer list for 2025–26"  
5. Push your branch and open a Pull Request (PR).  
6. Another Web Team member reviews & approves.  
7. Merge to main → GitHub Pages auto-deploys (~2 minutes).  

--------------------------------------------------
🔄 How Pull Requests (PRs) Work
--------------------------------------------------
GitHub uses **branches**, **commits**, and **pull requests** to manage changes.  
Here’s how it works step by step:

### 1. Branch → Your Safe Workspace
- A **branch** is like your own copy of the repo where you can work safely.  
- Example branch names:  
  - `update-officer-list`  
  - `add-jane-doe`  
  - `fix-footer-links`  

### 2. Commit → Save Points
- A **commit** is like hitting *Save* with a message.  
- Each commit records what changed and why.  
- Example commit messages:  
  - `Add Jane Doe to Meet the Web Team`  
  - `Update blood drive date in Events`  

### 3. Pull Request (PR) → Ask to Merge
- A PR is how you propose merging your branch back into `main`.  
- It lets other Web Team members **review** your changes first.  
- In the PR, you:  
  - Write a **title** → short and clear.  
  - Add a **description** → what changed and why.  

### 4. Review → Peer Check
- Another Web Team member looks at your PR.  
- They can:  
  - Approve ✅  
  - Suggest changes 📝  
- Nothing goes live until at least one other team member approves.  

### 5. Merge → Goes Live 🚀
- Once approved, the PR is merged into `main`.  
- GitHub Pages automatically redeploys the site within ~2 minutes.  

--------------------------------------------------
🧪 Practice: “Meet the Web Team” Page
--------------------------------------------------
To practice, new members should:  
1. Create a branch called `add-your-name`.  
2. Open `meet-the-web-team.md`.  
3. Add their name + role to the list.  
4. Commit changes.  
5. Open a Pull Request.  
6. Ask another Web Team member to review and approve.  

When merged, their name will appear on the page — and they’ll have learned the entire GitHub workflow 🎉  

--------------------------------------------------
📋 Common Updates
--------------------------------------------------
• Update Officers → edit /content/officers.html  
• Add Events → edit /content/events.html, upload flyers to /assets/docs/  
• Add Images → save in /assets/img/, reference in HTML with alt text  
• Create New Page → copy existing .html, adjust content, add link in nav  

--------------------------------------------------
🔑 Best Practices
--------------------------------------------------
• Use RELATIVE paths → href="css/style.css" (not /css/style.css)  
• Filenames lowercase + hyphens → blood-drive-2025.jpg  
• Always add alt text to images  
• Test on both desktop and mobile before merging  
• Do not commit secrets or personal student data  

--------------------------------------------------
📆 Yearly Checklist
--------------------------------------------------
At the start of each school year:  
- [ ] Update officer names in /content/officers.html  
- [ ] Update meeting times & events  
- [ ] Remove graduated seniors from org  
- [ ] Add new Web Team members  
- [ ] Promote President/VP to Owner  
- [ ] Verify custom domain + HTTPS still active  
- [ ] Confirm club Gmail is accessible  
