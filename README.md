<div align="center"><img src="public/lovable-uploads/bb7104f0-1d76-4755-b362-eacf4d81221a.png" width="112" alt="R Srujan"><h1>R Srujan</h1><strong>AI & Machine Learning Portfolio</strong>
<p>Environmental monitoring &nbsp;·&nbsp; Natural language processing &nbsp;·&nbsp; Price prediction</p>
<a href="https://github.com/rsrujan"><img alt="GitHub profile" src="https://img.shields.io/badge/GitHub-rsrujan-222736?style=flat-square&logo=github&logoColor=white"></a>
<a href="https://www.linkedin.com/in/r-srujan/"><img alt="Connect on LinkedIn" src="https://img.shields.io/badge/LinkedIn-R%20Srujan-0A66C2?style=flat-square"></a>
</div>Featured projects
I work with three different kinds of data across these projects. Sensor readings help me spot changes in water quality, text gives a classifier clues about a news article, and vehicle specifications help me estimate a price. Select a project to explore its source code.
Project	Question	Approach
🌊 EcoSafe	Which changes in industrial wastewater readings warrant a closer look?	A Python dashboard visualizes IoT sensor data and uses machine learning to flag possible contamination.
📰 Fake News Prediction	Can a model distinguish between articles labelled real and fake?	A TensorFlow classifier learns patterns in article text. Its predictions still need independent fact-checking.
🚗 Vehicle Price Prediction	What price would a regression model estimate for a given vehicle?	A Python regression model maps vehicle attributes to an estimated price.
Inside the portfolio





This repository contains the portfolio website. The [home page](src/pages/Index.tsx) brings together my background, skills and project cards. Each card links to a separate repository. The [contact form](src/components/Contact.tsx) opens a draft in the visitor’s email app so they can review and send it.
Run locally
Install Git and Node.js with npm. Open PowerShell or the VS Code terminal and run the following commands.
git clone https://github.com/rsrujan/gradient-tech-showcase.git
cd gradient-tech-showcase
npm ci
npm run dev
Open localhost:8080 or use the URL Vite prints if the port is busy. Save a change in [Projects.tsx](src/components/Projects.tsx) to see the updated card in your browser. Press Ctrl+C to stop the server.
<details>
<summary><strong>Customize the website</strong></summary>What to change	Where to edit
Introduction, portrait and résumé	[Hero.tsx](src/components/Hero.tsx)
Biography and technical skills	[About.tsx](src/components/About.tsx) · [Skills.tsx](src/components/Skills.tsx)
Project cards and repository links	[Projects.tsx](src/components/Projects.tsx)
Navigation and page order	[Navbar.tsx](src/components/Navbar.tsx) · [Index.tsx](src/pages/Index.tsx)
Email and social profiles	[Contact.tsx](src/components/Contact.tsx)
Colors, typography and spacing	[index.css](src/index.css) · [tailwind.config.ts](tailwind.config.ts)
Browser title and social preview	[index.html](index.html)
You can also edit the site in the Lovable project or use GitHub Codespaces.
</details><details>
<summary><strong>Build, preview and publish</strong></summary>npm run lint
npm run build
npm run preview
Open the preview URL printed by Vite. The production files are in dist/.
- Résumé — Place the PDF at public/resume.pdf or update the link in Hero.tsx.
- Project links — Open each card and confirm it leads to the intended repository.
- Hosting — Deploy dist/ to a static host or publish through Lovable. If the site lives under /gradient-tech-showcase/, configure the base path in [vite.config.ts](vite.config.ts) and check the portrait and résumé URLs.
- Custom domain — Follow Lovable’s domain setup guide if you publish there.
</details><div align="center">
  <strong>Interested in one of these projects?</strong><br>
  <a href="https://www.linkedin.com/in/r-srujan/">Connect on LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://github.com/rsrujan?tab=repositories">Explore my other repositorie
