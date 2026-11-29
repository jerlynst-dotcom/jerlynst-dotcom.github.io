# Publishing your portfolio on GitHub Pages (beginner guide)

Your site will live at **https://jerlynst-dotcom.github.io**. It's free, stays online if you change laptops, and has no tracking.

---

## 1. What's in the folder

```
portfolio/
├── index.html        the page (all your text lives here)
├── style.css         the look (brown theme, layout)
├── images/           project thumbnails (already included)
└── files/            resume, reports and Excel models (already included)
    ├── resume.pdf
    ├── sheng-siong-research-report.pdf
    ├── sheng-siong-research-model.xlsx
    ├── sheng-siong-lbo-memo.pdf
    ├── sheng-siong-lbo-model.xlsx
    └── pe-fund-model.xlsx
```

Everything is already in place. To replace a file later, upload a new one with the **same name**.

---

## 2. Create the GitHub repository

1. Sign in at github.com.
2. Click **+** (top right), then **New repository**.
3. **Repository name must be exactly:** `jerlynst-dotcom.github.io`
4. Set it to **Public**. Leave "Add a README" unticked. Click **Create repository**.

---

## 3. Upload your files (no command line needed)

1. On the empty repository page, click **uploading an existing file**.
2. Unzip `portfolio.zip` on your computer first. Open the unzipped `portfolio` folder, then drag in **what's inside it**: `index.html`, `style.css`, the `images` folder and the `files` folder. Don't drag in the outer `portfolio` folder itself.
3. Scroll down, type `Initial site`, click **Commit changes**.

---

## 4. Turn on GitHub Pages

1. In the repository, click **Settings**, then **Pages** in the left menu.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **main** and folder **/ (root)**, then **Save**.
4. Wait 1-3 minutes and refresh. A banner shows your live link.

If you see a 404, wait a couple more minutes and hard-refresh (Ctrl+Shift+R).

---

## 5. Activate the contact form (one time, 2 minutes)

The contact form sends messages to your inbox without visitors leaving the page. It uses FormSubmit, a free service with no account.

1. Open your **live** site and send yourself a test message through the form.
2. Check your inbox (and spam) at jerlynlamsiting@gmail.com for an email from FormSubmit asking you to **Activate** the form. Click the button.
3. Send another test message. It should now arrive in your inbox, and the page shows "Thanks! Your message has been sent."

If it ever fails, the page tells visitors to email you directly, so nobody is left stuck. Free limits are generous for a personal site. If you'd prefer a different service (for example Formspree), tell me and I'll swap it in.

---

## 6. Update it later

**In the browser:**
- Edit text: open the file on GitHub, click the pencil icon, change it, click **Commit changes**.
- Replace a file: open the folder, **Add file** then **Upload files**, upload the new version with the **same name**, commit.

The site refreshes about a minute after each commit. You can also just send me what you want changed and I'll give you a new version of the files.

---

## 7. Before you share the link

- Open the live site on your phone. Test the contact form, both Streamlit apps and every download.
- Your `resume.pdf` includes your phone number and is publicly downloadable. Consider uploading a version without it.
- Your report and memo PDFs show "@Biz Ops" under the title. Change it to your name if you'd like it to read as yours.
- Add the site link to LinkedIn and your resume.
- Free Streamlit apps sleep after inactivity. Open both apps yourself shortly before you send applications.

---

## Good to know

- **No tracking:** no analytics, cookies or external fonts. The only thing stored is a light/dark choice if a visitor taps the ◐ button.
- **Public files:** anything in `files/` can be downloaded by anyone.
- **Custom domain (optional):** possible under Settings > Pages, but it costs a domain fee.
