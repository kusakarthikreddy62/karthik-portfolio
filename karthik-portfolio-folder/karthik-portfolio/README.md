# Kusa Karthik, developer portfolio

Static site: HTML, CSS, JavaScript, Three.js and GSAP (loaded from a CDN). No build step.

## Files
- index.html: the whole site (content, styles, scripts)
- karthik.jpg: your photo
- repopilot.jpg, jobpilot.jpg, vip.jpg: project screenshots
- resume.pdf (download) and resume.png (preview), phone number removed

## Run locally
Run `python -m http.server` in this folder, then open http://localhost:8000

## Deploy on Vercel
Run `npx vercel --prod` in this folder. Choose no framework and no build command.

## Edit
- Availability text: search for `const STATUS` in index.html
- New screenshot: replace the .jpg, keeping the same name
- New resume: replace resume.pdf and resume.png (check for your phone number first)
