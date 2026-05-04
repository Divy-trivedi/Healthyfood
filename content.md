🥗 HealthyFood — AI-Powered Meal Delivery Landing Page
A fully responsive landing page for a fictional AI-powered meal delivery service, built with pure HTML5 and CSS3. Designed to showcase modern front-end fundamentals including CSS Grid, Flexbox, responsive design, and UI/UX best practices.
🔗 Live Demo →
Show Image

✨ Features

Fully Responsive — Mobile-first design across 4 breakpoints (544px / 704px / 944px / 1200px)
Mobile Navigation — Hamburger menu with full-screen overlay and smooth slide-in animation
CSS Grid & Flexbox — Complex multi-column layouts built without any CSS framework
Smooth Interactions — Hover effects, transitions, and card lift animations throughout
Semantic HTML5 — Proper use of <header>, <main>, <section>, <footer>, <nav>, <figure>
Component-Driven CSS — Reusable utility classes, a consistent spacing/typography scale
Ionicons Integration — Icon library loaded via ES module for sharp, scalable icons


## 📸 Screenshots

### 💻 Desktop View
![Desktop](img/screenshot/desktop-view.png)

### 📱 Mobile View
![Mobile](img/screenshot/mobile-view.png)



🛠️ Built With
TechnologyPurposeHTML5Semantic page structureCSS3Styling, Grid, Flexbox, animationsJavaScript (Vanilla)Mobile nav toggleIonicons 7Icon libraryGoogle Fonts (Rubik)Typography

📐 Page Sections
SectionDescriptionHeader / NavSticky-ready header with logo and CTA nav linkHeroFull-width two-column hero with customer social proofFeatured InLogo strip of press mentionsHow It Works3-step process with app screenshotsMealsMeal cards with dietary tags, nutrition info, and ratingsTestimonials + GalleryCustomer quotes alongside a photo gallery gridPricingTwo-tier pricing cards with feature listsCTA FormSign-up section with name, email, and query fieldsFooterMulti-column footer with social links and navigation

📱 Responsive Breakpoints
1200px  →  Large laptop   — font scale reduction, hero gap tightened
944px  →  Tablet (land)  — 2-col grids, hero stacks, hamburger menu
704px  →  Tablet (port)  — full single column, CTA image repositions
544px  →  Mobile         — final font scale, spacing condensed

🚀 Getting Started
No build tools or dependencies required. Just clone and open.
bashgit clone https://github.com/your-username/healthyfood.git
cd healthyfood
Then open index.html in your browser — or use the Live Server VS Code extension for hot reload.

📁 Project Structure
healthyfood/
├── index.html
├── css/
│   ├── style.css        # Main styles — typography, layout, components
│   └── media.css      # All responsive media queries
├── img/
│   ├── hero.png
│   ├── customers/       # Customer avatars and testimonial photos
│   ├── meals/           # Meal card images
│   ├── gallery/         # Gallery grid images
│   ├── logos/           # Press logo images
│   └── app/             # App screenshot images
└── README.md

🎓 What I Learned

Building complex layouts with CSS Grid (multi-column, asymmetric, and auto-fit grids)
Writing a design system from scratch — spacing scale, type scale, color tokens, reusable utility classes
Implementing responsive design without a framework using well-structured media queries
Creating a mobile navigation overlay with CSS transitions and vanilla JS class toggling
Using CSS pseudo-elements (::before, ::after) for decorative circular backgrounds behind step images
Structuring CSS into logical layers — reset → base → layout → components → utilities → queries


🔮 Planned Improvements

Scroll-triggered fade-in animations (Intersection Observer API)
Dark mode toggle using CSS custom properties
Pricing toggle (monthly / yearly billing switch)
Full accessibility audit (ARIA labels, keyboard navigation, skip link)
Lighthouse performance optimization (WebP images, lazy loading)


📄 License
This project is open source and available under the MIT License.

🙏 Acknowledgements
Design inspired by Jonas Schmedtmann's HTML & CSS course. Built independently as a learning and portfolio project.

<p align="center">Made with ❤️ and a lot of CSS</p>






