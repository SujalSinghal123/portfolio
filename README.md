# Sujal Singhal - Portfolio (static, no build step)

Open `index.html` to preview. Deploy: drag this folder into Vercel / Netlify, or push to GitHub and import in Vercel
(Framework preset: Other, no build command, output directory: `.`).

## Edit content
`CONFIG` and `DATA` objects at the top of the main `<script>` in `index.html`: email, links, projects, experience, skills, achievements, resume URL (`CONFIG.resumeUrl`, currently the Google Drive link).
Case studies live in the `CS` object near the end of the script. Review them and edit anything that does not match your own experience.

## Features
Pick-a-door cards, story timeline, skills explorer, 3D ID card, 5-step contact form (mailto fallback), architecture explorer,
Fundsroom race-condition simulation, GitHub activity (live from the public API once deployed; falls back to repo links),
case-study modals, Ctrl+K terminal (try `help`, `sudo hire sujal`), recruiter mode, accent colour switcher, Konami code.

## Add your assets
- Project screenshots: put files in `images/projects/<project>/` and add them to that project's `shots` array in `DATA.projects`
  (ecommerce-autopilot and blog are waiting for real screenshots).
- Certificates: `images/certificates/`.

## Contact form
No endpoint is set, so the form opens a pre-filled email to singhalsujal1234@gmail.com. When you have a Formspree endpoint,
set `CONFIG.formEndpoint = "https://formspree.io/f/xxxxxxxx"`.
