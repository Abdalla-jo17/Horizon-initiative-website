# Horizon Initiative — free NGO / community organization website

A responsive, premium-style static website built with HTML, CSS and JavaScript. It can be hosted free with GitHub Pages.

## 1. Customize the website

Open `index.html` and replace:
- `Horizon Initiative` with your organization name.
- The sample mission, program descriptions and footer text with your real information.
- `YOUR_EMAIL@example.com` in the form action with the email address where you want to receive enquiries.

Example:
`https://formsubmit.co/yourname@gmail.com`

The first time someone submits the form, FormSubmit sends an activation email to that address. Open it and confirm the activation. Check spam/junk if it does not appear. After activation, submissions are delivered to your inbox.

## 2. Publish free with GitHub Pages

1. Sign in or create an account at https://github.com/.
2. Click **New repository**.
3. Name it `your-organization-website`.
4. Choose **Public**, then create the repository.
5. Upload `index.html`, `styles.css`, `script.js`, and `README.md` to the repository root.
6. Open **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**.
8. Select branch `main` and folder `/ (root)`, then click **Save**.
9. Wait a few minutes. Your website will be available at:
   `https://YOUR-GITHUB-USERNAME.github.io/your-organization-website/`

For a repository named `YOUR-GITHUB-USERNAME.github.io`, the site address is:
`https://YOUR-GITHUB-USERNAME.github.io/`

## 3. Optional: upload with Git from VS Code

Open a terminal in this project folder and run:

```bash
git init
git add .
git commit -m "Create organization website"
git branch -M main
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/your-organization-website.git
git push -u origin main
```

If Git asks you to authenticate, sign in through the browser or use GitHub's supported authentication method. Do not put passwords or access tokens in source files.

## Important form and privacy notes

- GitHub Pages is static hosting; it does not run a private server or store submissions.
- FormSubmit is a third-party form relay. Its free availability, limits and privacy terms can change; review its current terms before collecting sensitive information.
- Never request passwords, identity document numbers, payment card details or sensitive personal information through this public form.
- Add your organization's real privacy notice, contact details and safeguarding information before launch.
- The form currently uses a CAPTCHA option to reduce spam.
- Replace the sample stock photos with images you own or have permission to use.
- Google Fonts and the sample Unsplash images need an internet connection to load.
