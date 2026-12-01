Gunjan Khatri · AI/ML Portfolio

Personal portfolio website for Gunjan Khatri, engineering student at Ramrao Adik Institute of Technology (D.Y. Patil University), Navi Mumbai. It highlights AI/ML work, skills, and the current project, SkinScan.

Live site: https://your-domain.com (replace with your domain or Vercel URL after deployment)

Features
Light and dark mode with a toggle that remembers your choice
Responsive layout for desktop and mobile
Typing animation in the hero and fade-in sections on scroll
Respects the reduced-motion accessibility setting
Single-file build: one index.html with no dependencies or build step
Sections
About: professional summary, education, location, and availability
Skills: languages, AI and machine learning, web and backend, tools and testing
Project: SkinScan, a deep learning skin lesion classifier
Contact: email, phone, GitHub, and LinkedIn
Project: SkinScan

SkinScan is a deep learning classifier for dermatoscopic images of pigmented skin lesions. It uses transfer learning with EfficientNet-B0 on the HAM10000 dataset, reports macro-F1 and melanoma recall, and uses Grad-CAM heatmaps to show which image regions influenced each prediction. The model is served through a FastAPI backend with a React and TypeScript interface.

SkinScan is a research prototype for education and research only. It is not intended for clinical use.

Run locally
Clone or download this repository.
Open index.html in any modern browser.
Deploy

Hosted on Vercel as a static site:

Import this repository in the Vercel dashboard (Add New → Project).
Keep the detected settings (framework preset: Other) and click Deploy.
Every push to the main branch redeploys automatically.

To use a custom domain, add it under Settings → Domains in the Vercel project and follow the DNS instructions shown there.

Customize

All content and styling live in index.html:

Colors: the :root block (light mode) and the :root[data-theme="dark"] block (dark mode). Change the --accent values to update the accent color.
Text: search for the section headings or the hero text to find the content you want to edit.
Contact links: search for mailto, tel, github.com, and linkedin.com.
Contact
Email: gunjan2020khatri@gmail.com
GitHub: https://github.com/gunjankhatri31
LinkedIn: https://www.linkedin.com/in/gunjan-khatri-29251b372
