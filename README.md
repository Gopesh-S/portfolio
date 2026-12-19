# Gopesh S — Portfolio

Static portfolio (HTML, CSS, JS). No build step.

## Publish on GitHub Pages
1. Create a repo named `Gopesh-S.github.io` (or replace the files of your existing one).
2. Upload everything in this folder, keeping the structure:
   - `index.html`
   - `assets/Gopesh_S_.pdf`
   - `assets/certificates/` (full images) and `assets/certificates/thumbs/` (previews)
3. Settings → Pages → Deploy from branch → `main` / root.

## Edit content
Open `index.html` and look for the `// TODO` comments near the data arrays (skills, projects, certificates `CE`).
To replace the resume, overwrite `assets/Gopesh_S_.pdf` (keep the same file name).

## Contact form (EmailJS)
The form sends mail through EmailJS, so messages arrive in gopeshmuhil@gmail.com without the visitor leaving the page.

1. Sign in at https://dashboard.emailjs.com
2. **Email Services** → add Gmail → copy the **Service ID**.
3. **Email Templates** → create a template. Set *To Email* to gopeshmuhil@gmail.com, *Reply-To* to `{{from_email}}`, and use these variables in the subject/body:
   `{{from_name}}`, `{{from_email}}`, `{{subject}}`, `{{message}}` → copy the **Template ID**.
4. **Account → General** → copy your **Public Key**.
5. In `index.html`, find `const EMAILJS=` near the top of the script and paste the three values:
   `publicKey`, `serviceId`, `templateId`.
6. (Recommended) In EmailJS → Security, restrict the key to your site domain (gopesh-s.github.io).

Until the three values are filled in, the form falls back to opening the visitor's email app.
