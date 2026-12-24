# Ira Tyagi | Portfolio
This is the approved portfolio exported as a static website. No server, build process, API key or subscription is required to run its features.

## Before publishing
The portfolio includes your portrait, project materials, email and approved résumé (including phone number and LinkedIn link). A public repository and published site expose these files to anyone, including search engines. Only proceed when you are comfortable sharing them. Your existing ChatGPT-hosted site is unchanged.

## Preview on your Mac
1. Double-click the ZIP file in Finder to extract it.
2. Open index.html in Chrome or Safari. Keep the assets folder, style.css and script.js beside it.
3. Click the project cards, try the zoom controls and download the résumé. "Get in touch" opens the default email app if one is configured.

## Publish for free after approval
1. Sign in to https://github.com.
2. Choose **New repository**. Name it YOUR-USERNAME.github.io, replacing YOUR-USERNAME with the exact GitHub account username. For example, if the username is iratyagi, use iratyagi.github.io. Choose **Public** for free hosting. Initialize it with a README if desired.
3. In the repository, use **Add file > Upload files**. Drag the **contents** of this extracted folder onto the upload page, including index.html, style.css, script.js and the whole assets folder. Do not upload the ZIP itself or a parent folder. README.md and AUDIT.md are optional. The empty .nojekyll file is included; if Finder hides it, press Command + Shift + Period to show hidden files. Commit the files to main. If the upload interface omits dotfiles, create a file named .nojekyll at the root using GitHub's New file option (a short comment is sufficient).
4. Open **Settings > Pages**. Set the publishing source to **Deploy from a branch**, choose branch **main**, select **/ (root)**, then save.
5. Check Settings > Pages and the Actions tab for deployment status. The site URL will be https://YOUR-USERNAME.github.io/ when deployment succeeds. Open it in a private browser window to verify it is available to recruiters. Enable HTTPS if the setting is available.
6. To update the site, upload the changed files into the same repository and commit. To take Pages offline, use the unpublish option in Pages settings. The underlying public repository may still expose the files; make it private or remove personal materials if you intend to withdraw them from public access.

## Optional custom address
You can keep the free GitHub Pages address indefinitely within GitHub's terms and limits. If you purchase a domain later, use your registrar's DNS settings and GitHub Pages' custom domain settings. Follow the official documentation for the exact records, verify domain ownership and enforce HTTPS once available.

## Official GitHub guides
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

## File structure
- index.html — content and navigation
- style.css — original responsive styling and font licenses
- script.js — project dialogs, galleries and mobile menu
- assets/ — six supplied images, three local fonts and approved résumé PDF
- .nojekyll — serves the static site without Jekyll
