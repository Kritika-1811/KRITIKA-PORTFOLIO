SOFTWARE REQUIREMENTS SPECIFICATION
IEEE Std 830-1998 Compliant
Gargi Narula
Personal Portfolio Website
gargi-narula.vercel.app  (target URL)
Document Title
Software Requirements Specification (SRS)
System / Product
Gargi Narula – Personal Portfolio Website
Client / Owner
Gargi Narula
Degree
B.Tech – Computer Science Engineering (Data Science)
Institution
Prestige Institute of Engineering Management & Research (PIEMR), Indore
Year
2024–2028  |  Currently 2nd Year  |  CGPA: 8.5
Document Version
v1.0  –  Initial Release
Date
April 2026
Status
Client-Ready  |  Ready for Antigravity / Developer Handoff
Target Platform
Web (Desktop + Mobile Responsive)  |  Hosted on Vercel / Netlify
Contact
garginarula3@gmail.com  |  +91-8817459143
LinkedIn
linkedin.com/in/gargi-narula-a6bb87381
1. INTRODUCTION
1.1  Purpose
This Software Requirements Specification (SRS) document defines all functional and non-functional requirements for the design, development, and deployment of Gargi Narula's personal portfolio website. The portfolio is a client-ready, professional web product intended to showcase her academic profile, technical skills, projects, achievements, and contact information to recruiters, internship managers, and collaborators.
This document is written in IEEE Std 830-1998 format and serves as the complete developer handoff specification for the development team (e.g., on Antigravity or any web development platform).
1.2  Scope
The product is a single-owner personal portfolio website named 'Gargi Narula – Portfolio'. The website will:
Present Gargi's personal brand as a Computer Science Engineering student specialising in Data Science
Showcase 2+ projects with descriptions, tech stack, and outcomes
Display skills, education, certifications, and extracurricular achievements
Allow visitors to contact Gargi via a working contact form and social links
Be fully responsive across mobile, tablet, and desktop devices
Be deployable on Vercel or Netlify with a custom domain
1.3  Definitions, Acronyms, and Abbreviations
Term
Definition
SRS
Software Requirements Specification
UI
User Interface
UX
User Experience
FR
Functional Requirement
NFR
Non-Functional Requirement
CTA
Call to Action (e.g. 'Hire Me', 'Download CV' buttons)
SPA
Single Page Application
SEO
Search Engine Optimisation
WCAG
Web Content Accessibility Guidelines
API
Application Programming Interface (used for contact form)
PIEMR
Prestige Institute of Engineering Management & Research
GDGoc
Google Developer Group on Campus
SIH
Smart India Hackathon
1.4  References
IEEE Std 830-1998 – IEEE Recommended Practice for Software Requirements Specifications
WCAG 2.1 – Web Content Accessibility Guidelines, W3C
Google PageSpeed Insights – Performance benchmarking tool
Antigravity Platform Documentation – antigravity.ai
Vercel Deployment Docs – vercel.com/docs
1.5  Overview of This Document
Section 1 – Introduction: Purpose, scope, definitions
Section 2 – Overall Description: Product perspective, users, constraints
Section 3 – Page Structure & Content Requirements: Every section/page of the website
Section 4 – Functional Requirements: Complete FR list
Section 5 – Non-Functional Requirements: Performance, SEO, security, accessibility
Section 6 – UI/UX Design Specification: Colours, fonts, layout, components
Section 7 – Use Case Scenarios: 5 visitor interaction use cases
Section 8 – External Interface Requirements: APIs, integrations
Section 9 – Assumptions & Constraints
Section 10 – Future Enhancements
2. OVERALL DESCRIPTION
2.1  Product Perspective
The portfolio website is a standalone, static/semi-static web application. It is not connected to any backend database. All content is hard-coded or sourced from a headless CMS (optional). The site will be built as a Single Page Application (SPA) or multi-section scrollable page using React.js with Tailwind CSS, and deployed on Vercel.
The website will serve as Gargi Narula's primary digital identity — functioning as an online resume, project showcase, and first contact point for recruiters, companies, and academic collaborators.
2.2  Product Functions – Site Sections at a Glance
#
Section / Page
Purpose
1
Hero / Banner
Full-screen opening with name, role, and primary CTAs
2
About Me
Personal bio, photo, quick stats (CGPA, college, year)
3
Skills
Categorised skill tags/cards with proficiency indicators
4
Projects
Project cards with descriptions, tech stack, and links
5
Education
Academic timeline – degree, college, CGPA, coursework
6
Achievements
Sports awards, hackathons, events, workshops
7
Extracurriculars
Club memberships and campus involvement
8
Contact
Email form + LinkedIn / phone / email links
2.3  User Classes
2.3.1  Recruiters / HR Professionals
Primary audience. They visit to quickly scan skills, projects, and contact info. Need fast load time, clear CTAs, and a downloadable CV.
2.3.2  College Faculty / Project Evaluators
Review the academic profile, project depth, and certifications. Require structured content with technical detail.
2.3.3  Peer Developers / Collaborators
Interested in Gargi's tech stack, GitHub links, and project code quality. Want direct links to repositories.
2.3.4  General Visitor
Friends, family, or anyone who receives the portfolio link. Needs an engaging, easy-to-navigate experience.
2.4  Operating Environment
Platforms: Desktop browsers (Chrome, Firefox, Edge, Safari) and mobile browsers (iOS Safari, Android Chrome)
Minimum screen width supported: 320px (small mobile) up to 2560px (large desktop)
Hosting: Vercel (preferred) or Netlify — static CDN deployment
Domain: Custom domain (e.g. gargi-narula.dev or via Antigravity-generated URL)
Internet: Requires active connection; no offline mode required
2.5  Design & Implementation Constraints
Must be deployable as a static site (no server-side backend required in v1.0)
Contact form must work without a custom backend — use EmailJS or Formspree
Total page weight must remain under 3MB for fast mobile load
All images must be optimised (WebP format, lazy-loaded)
Must comply with WCAG 2.1 Level AA accessibility standards
No paid third-party APIs unless free tier covers full usage
3. PAGE STRUCTURE & CONTENT REQUIREMENTS
This section defines the exact content, copy, and structural requirements for every section of the website. The developer must implement all sections as described below. All text content is final and client-approved.
3.1  Section: Hero / Banner
Section ID
SEC-01
Layout
Full viewport height (100vh), centred content, background gradient or subtle animated pattern
Position
First visible section on page load – above the fold
Required Content:
Hi, I'm 
Greeting line:
Gargi Narula 
Name (large display):
Computer Science Engineering Student | Data Science Enthusiast | Builder & Leader 
Role / tagline:
B.Tech CSE @ PIEMR, Indore  |  CGPA: 8.5  |  2nd Year  |  SIH Participant 
Sub-description (1 line):
View My Work  (scrolls to Projects section) 
Primary CTA button:
Download CV  (links to PDF of resume) 
Secondary CTA button:
LinkedIn  |  GitHub  |  Email 
Social icons (linked):
Design Notes:
Animated text typing effect on role/tagline line
Floating particle background or soft gradient (navy to white)
Photo of Gargi (circular, right side on desktop / top on mobile)
3.2  Section: About Me
Section ID
SEC-02
Layout
Two-column: left = photo/stats card, right = bio text
Bio Text (final copy — use exactly):
Hey! I'm 
Gargi Narula
A motivated and passionate Computer Science Engineering student at PIEMR, Indore, currently in my second year with a CGPA of 8.5. I specialise in Data Science and love using technology to solve real-world problems.
I've built projects ranging from a career counselling web prototype at Smart India Hackathon to a Banking Management System in C++ — each one pushing me to grow as a developer and problem-solver. Beyond code, I'm a leader, a coordinator, and yes — a three-time sports medal winner at Urjotsav 2K25.
I'm currently exploring Python and Data Science, contributing to GDGoc PIEMR, and actively looking for internships where I can learn, contribute, and build meaningful things.
Quick Stats Cards (display as 4 stat boxes below bio):
Stat
Stat
Stat
Stat
8.5 / 10
CGPA
2nd Year
B.Tech CSE
2+
Projects Built
3
Sports Awards
3.3  Section: Skills
Section ID
SEC-03
Layout
Grid of category cards, each card lists skills as pill/badge tags
Skill Categories and Content:
Category
Skills
Programming Languages
C  |  C++  |  Python (Learning)
Web Technologies
HTML5  |  CSS3  |  Responsive Web Design
Tools & Software
MS Office (Word, Excel, PPT)  |  Canva  |  Git (Basic)
Data Science (Learning)
Python for Data Analysis  |  NumPy  |  Pandas  |  Matplotlib
Design
UI/UX Prototyping  |  Canva Graphic Design  |  Figma (Basic)
Soft Skills
Leadership  |  Communication  |  Problem Solving  |  Time Management  |  Creativity  |  Teamwork
Languages
English (Fluent)  |  Hindi (Native)
Design Notes:
Each skill displayed as a coloured pill/chip badge
Category icons displayed with each card header (e.g. code icon for Programming)
Animate skills in on scroll (fade-in or slide-up)
3.4  Section: Projects
Section ID
SEC-04
Layout
Card grid (2 columns desktop / 1 column mobile), each card has thumbnail, title, tags, description, and links
Project 1: EduGuide – Career Counselling Web Prototype
Project Name
EduGuide – Career Counselling Web System
Category
Web Application  |  UI/UX Design
Event
Smart India Hackathon (SIH) 2024
My Role
UI/UX Designer & Frontend Developer
Tech Stack
HTML  |  CSS  |  JavaScript  |  Canva (wireframing)  |  GitHub
Status
Prototype Complete
GitHub Link
[Add your GitHub repo URL here]
Live Demo
[Add live demo URL if hosted]
Project Description (use this copy on the card):
EduGuide is a web-based career counselling platform built at Smart India Hackathon 2024. It helps students discover personalised career paths through structured guidance, aptitude assessments, and a counsellor connection portal. I led the UI/UX design across 8 core screens and developed the responsive frontend prototype.
Key Highlights (bullet list on card):
Designed 8+ responsive UI screens for student dashboard, assessment, and career recommendation modules
Built fully responsive HTML/CSS prototype with mobile-first approach
Created user journey wireframes and information architecture in Canva
Collaborated in a team under hackathon time pressure — demonstrated leadership and time management
Project 2: Banking Management System
Project Name
Banking Management System
Category
Console Application  |  OOP / C++
Type
Academic Semester Project
My Role
Sole Developer
Tech Stack
C++  |  OOP Concepts  |  File I/O
Status
Completed
GitHub Link
[Add your GitHub repo URL here]
Project Description (use this copy on the card):
A console-based banking management system developed in C++ that simulates core banking operations including account creation, deposits, withdrawals, fund transfers, and persistent data storage using File I/O. Implements all four pillars of OOP: encapsulation, inheritance, polymorphism, and abstraction.
Key Highlights (bullet list on card):
Implemented classes for Account, SavingsAccount, and CurrentAccount using inheritance hierarchy
File I/O for persistent data — account data survives program restart
Input validation and error handling for all transaction operations
Demonstrates clean code structure with separation of concerns
3.5  Section: Education
Section ID
SEC-05
Layout
Vertical timeline or clean card layout
Degree / Qualification
Institution
Duration
Grade
B.Tech – CSE (Data Science)
PIEMR, Indore (RGPV)
2024 – 2028
8.5 CGPA
Relevant Coursework (display as tags below card):
Data Structures & Algorithms  |  Object-Oriented Programming  |  Database Management Systems  |  Operating Systems  |  Computer Networks  |  Python for Data Science  |  Web Technologies  |  Discrete Mathematics
3.6  Section: Achievements
Section ID
SEC-06
Layout
Two sub-sections: Sports Achievements (cards with medal icons) + Technical Events (timeline or list)
3.6.1  Sports Achievements
Position
Sport
Event
🥇 1st Place
Kho-Kho
Urjotsav 2K25 – Inter-College Sports Fest
🥈 2nd Place
Kabaddi
Urjotsav 2K25 – Inter-College Sports Fest
🥈 2nd Place
Basketball
Urjotsav 2K25 – Inter-College Sports Fest
3.6.2  Technical Events & Certifications
Event / Achievement
Details
Smart India Hackathon (SIH) 2024
Participant & Developer – Built EduGuide web prototype
Code Urja 1.0 – Hackathon
Coordinator & Participant – Managed 100+ participant event
Tech-O-Tsav 2025
Innovation Expo Participant – Showcased technical project
Ujjain Saur Urja Mela 2025
Participant – Solar & sustainable energy awareness event
Workshop: Data Structures & Algorithms
Completed hands-on DSA workshop at PIEMR
3.7  Section: Extracurriculars & Clubs
Section ID
SEC-07
Layout
Simple icon + text cards, displayed in a 2-column grid
Club / Organisation
Role & Activities
GDGoc PIEMR (Google Developer Group on Campus)
Active Member – Developer events, workshops, and tech talks
Science Club – PIEMR
Member – Science exhibitions, STEM awareness, and ideation sessions
Hobbies (display as icon tags):
Travelling  |  Cooking  |  Sports
3.8  Section: Contact
Section ID
SEC-08
Layout
Dark navy background full-width section; left = contact form, right = contact details + social links
Contact Form Fields (required):
Full Name  [text input, required]
Email Address  [email input, required, validated]
Subject  [text input, required]
Message  [textarea, min 20 chars, required]
Send Message  [submit button — connected to EmailJS / Formspree]
Contact Details (right panel):
garginarula3@gmail.com 
Email:
+91-8817459143 
Phone:
linkedin.com/in/gargi-narula-a6bb87381 
LinkedIn:
Indore, Madhya Pradesh, India 
Location:
Open to Internships & Collaborations 
Availability:
Section CTA text:
"Have an opportunity, project idea, or just want to say hi? I'd love to hear from you. Let's build something great together."
4. FUNCTIONAL REQUIREMENTS
4.1  Navigation & Routing
ID
Requirement
Description
FR-NAV-01
Sticky Navbar
Top navbar stays fixed on scroll; shows section links and 'Hire Me' CTA
FR-NAV-02
Smooth Scroll
Clicking nav links smoothly scrolls to the target section
FR-NAV-03
Active Link Highlight
Current section link is highlighted in navbar during scroll
FR-NAV-04
Mobile Hamburger Menu
Hamburger icon on mobile opens a full-screen nav overlay
FR-NAV-05
Back to Top Button
Floating button appears after scrolling 300px; returns to top on click
4.2  Hero Section
ID
Requirement
Description
FR-HER-01
Typed Animation
Role/tagline cycles through 3–4 phrases using a typing animation library
FR-HER-02
CTA – View Work
Scrolls user to Projects section
FR-HER-03
CTA – Download CV
Opens/downloads Gargi's resume PDF in a new tab
FR-HER-04
Social Icon Links
LinkedIn, GitHub, Email icons open correct links in new tab
FR-HER-05
Profile Photo
Displays Gargi's photo in circular frame with subtle animation on load
4.3  Projects Section
ID
Requirement
Description
FR-PRJ-01
Project Cards
Each project displayed as a card with title, description, tech badges, and links
FR-PRJ-02
Tech Stack Badges
Tags showing HTML, CSS, C++ etc. per project
FR-PRJ-03
GitHub Link
Clicking 'View Code' opens GitHub repo in new tab
FR-PRJ-04
Live Demo Link
Clicking 'Live Demo' opens deployed project URL (if available)
FR-PRJ-05
Hover Effect
Card lifts/glows on hover with smooth CSS transition
4.4  Contact Form
ID
Requirement
Description
FR-CON-01
Form Validation
All fields validated before submission; inline error messages shown
FR-CON-02
Email Delivery
On submission, email sent to garginarula3@gmail.com via EmailJS/Formspree
FR-CON-03
Success Message
'Message sent successfully!' displayed after submission; form is cleared
FR-CON-04
Error Handling
If submission fails, a friendly error message is shown to the visitor
FR-CON-05
Spam Prevention
Honeypot field or reCAPTCHA v3 to prevent bot submissions
4.5  General / Global
ID
Requirement
Description
FR-GEN-01
Dark Mode Toggle
Optional dark/light mode switch in navbar
FR-GEN-02
Scroll Animations
Elements animate into view on scroll (fade-in / slide-up)
FR-GEN-03
Loading Screen
Branded loading animation shown for 1–2 seconds on first load
FR-GEN-04
404 Page
Custom styled 404 page with link back to homepage
FR-GEN-05
Resume Download
Latest CV always downloadable from Hero and navbar
5. NON-FUNCTIONAL REQUIREMENTS
5.1  Performance
ID
Requirement
Target Metric
NFR-PERF-01
Page Load Speed
First Contentful Paint (FCP) < 2 seconds on 4G connection
NFR-PERF-02
Google PageSpeed
Lighthouse score > 90 on both Mobile and Desktop
NFR-PERF-03
Image Optimisation
All images in WebP format; lazy-loaded below the fold
NFR-PERF-04
Bundle Size
Total JS bundle size < 200KB gzipped
NFR-PERF-05
Time to Interactive
TTI < 3.5 seconds on standard broadband
5.2  Responsiveness
ID
Requirement
Target
NFR-RES-01
Mobile Responsive
Fully functional at 320px – 767px (iPhone SE to large phones)
NFR-RES-02
Tablet Responsive
Layout adapts correctly at 768px – 1023px
NFR-RES-03
Desktop Layout
Full design at 1024px and above up to 2560px
NFR-RES-04
Touch Targets
All tappable elements min 44x44px on mobile
5.3  SEO (Search Engine Optimisation)
NFR-SEO-01: Meta title set to 'Gargi Narula | CSE Student & Developer – Portfolio'
NFR-SEO-02: Meta description tag describing Gargi's profile and skills (150–160 characters)
NFR-SEO-03: All images have descriptive alt attributes
NFR-SEO-04: Semantic HTML used throughout (header, main, section, article, footer)
NFR-SEO-05: Open Graph (OG) tags for rich preview when shared on LinkedIn/WhatsApp
NFR-SEO-06: robots.txt and sitemap.xml generated for Vercel deployment
5.4  Accessibility
NFR-ACC-01: WCAG 2.1 Level AA compliance
NFR-ACC-02: Keyboard navigable – all interactive elements reachable via Tab key
NFR-ACC-03: Minimum contrast ratio 4.5:1 for normal text
NFR-ACC-04: ARIA labels on icon-only buttons and form inputs
NFR-ACC-05: Focus indicators visible on all interactive elements
5.5  Security
NFR-SEC-01: Site served over HTTPS — enforced by Vercel/Netlify
NFR-SEC-02: No sensitive data (API keys) exposed in frontend code — use environment variables
NFR-SEC-03: Contact form includes spam protection (honeypot or reCAPTCHA)
NFR-SEC-04: Content Security Policy (CSP) headers configured on hosting platform
5.6  Maintainability
NFR-MAIN-01: Codebase follows component-based architecture (React components for each section)
NFR-MAIN-02: All static content (text, links, skills list) stored in a single data.js config file for easy updates
NFR-MAIN-03: README.md in GitHub repo documents how to update content and redeploy
NFR-MAIN-04: CSS handled entirely via Tailwind utility classes — no custom CSS files
6. UI / UX DESIGN SPECIFICATION
6.1  Colour Palette
Colour Role
Hex Code
Used For
Primary – Deep Navy
#1A3C6B
Navbar, section banners, headings, buttons
Accent – Ocean Blue
#2E75B6
CTA buttons, links, skill badges, hover states
Background – Sky Light
#EFF6FF
Section alternating backgrounds, card fills
Card Background
#FFFFFF
Project cards, skill cards
Text – Dark
#1F2D3D
Body text, descriptions
Text – Medium
#4A5568
Subheadings, metadata, placeholders
Gold – Highlight
#D97706
Achievement badges, trophy icons, CTA hover
Success Green
#15803D
Form success messages, available status
6.2  Typography
Element
Font
Size / Weight
Display Name (Hero)
Inter or Poppins (Google Font)
64px / 700 Bold
Section Headings
Inter or Poppins
36px / 700 Bold
Sub-headings
Inter
24px / 600 Semibold
Body Text
Inter
16px / 400 Regular
Skill / Tech Badges
Inter
13px / 500 Medium
Navigation Links
Inter
15px / 500 Medium
Button Text
Inter
15px / 600 Semibold
6.3  Component Specifications
Navbar
Transparent on hero section, solid navy background after 80px scroll
Logo: 'GN' monogram or 'Gargi Narula' text on left
Nav links: About | Skills | Projects | Achievements | Contact
Right side: 'Hire Me' button (navy filled, white text) + Dark Mode toggle
Project Card
White card, 12px border radius, subtle drop shadow
Top section: Project thumbnail image or coloured gradient banner with project icon
Body: Project title (bold), short description (2–3 lines), tech stack badge row
Footer: 'View Code' (outline button) + 'Live Demo' (filled button)
Hover: card lifts 4px with shadow increase (CSS transition 0.3s)
Skill Badge
Rounded pill shape, coloured by category (e.g. blue for programming, green for soft skills)
Icon + label text inside each badge
Hover: slight scale-up and colour darken
Achievement Card
Icon (trophy/medal emoji or SVG) prominently displayed
Title, subtitle (event name), and year
Gold border or accent for sports awards
6.4  Animation & Interaction
Scroll-triggered entrance: Sections fade/slide up as they enter viewport (use Framer Motion or AOS library)
Hero typing animation: Typewriter effect cycling through role descriptions
Navbar transition: Background fades in on scroll past hero
Button hover: Background fill transition, scale 1.02
Project card hover: translateY(-4px) + box-shadow increase
Loading screen: Animated 'G N' initials or wave loader for 1.5s on first visit
7. USE CASE SCENARIOS
Use Case 01 – Recruiter Views Portfolio
Use Case ID
UC-01
Name
Recruiter Visits Portfolio to Evaluate Candidate
Actor
Recruiter / HR Professional
Description
A recruiter visits Gargi's portfolio after receiving her application, scans her skills and projects, downloads her CV, and clicks to her LinkedIn.
Preconditions
Website is deployed and live. Recruiter has the portfolio URL.
Main Flow
1. Recruiter opens URL in Chrome browser
2. Hero section loads; name, role, and CTA visible immediately
3. Recruiter scrolls to Skills — scans C++, Python, HTML/CSS
4. Scrolls to Projects — reads EduGuide and Banking System cards
5. Clicks 'Download CV' — PDF opens in new tab
6. Clicks LinkedIn icon — opens Gargi's LinkedIn profile in new tab
7. Scrolls to Contact — notes email address
8. Leaves with positive impression
Postconditions
Recruiter has CV, LinkedIn URL, and email. May submit job/internship invite.
Alt Flow
3a. Mobile: Skills collapse to single column — still readable
5a. CV not updated: Old version opens — NFR reminder to keep CV current
Use Case 02 – Visitor Sends Contact Message
Use Case ID
UC-02
Name
Visitor Submits Contact Form
Actor
General Visitor / Collaborator
Description
A visitor fills in the contact form to reach out to Gargi for a project collaboration.
Preconditions
Website is live. EmailJS/Formspree is configured with Gargi's email.
Main Flow
1. Visitor scrolls to Contact section
2. Fills Name, Email, Subject, and Message fields
3. Clicks 'Send Message'
4. System validates all fields
5. Form data submitted via EmailJS API
6. Success message shown: 'Message sent! Gargi will get back to you soon.'
7. Form fields cleared
8. Gargi receives email at garginarula3@gmail.com
Postconditions
Email delivered to Gargi. Visitor sees success confirmation.
Alt Flow
4a. Empty field: Inline error 'This field is required' shown below input
5a. EmailJS fails: Error message shown — visitor advised to email directly
3a. Bot submission: Honeypot/reCAPTCHA blocks request silently
Use Case 03 – Peer Developer Checks Projects
Use Case ID
UC-03
Name
Developer Explores Project Code on GitHub
Actor
Peer Developer / Collaborator
Description
A developer visits the portfolio to review Gargi's code quality and project structure on GitHub.
Preconditions
GitHub repo links are correctly added to project cards.
Main Flow
1. Visitor arrives at portfolio from a developer community post
2. Skips to Projects section via navbar
3. Reads EduGuide card — notes HTML/CSS tech badges
4. Reads Banking System card — notes C++/OOP badges
5. Clicks 'View Code' on Banking System card
6. GitHub repo opens in new tab
7. Developer reviews README, code structure, and commits
Postconditions
Developer has reviewed code and may star repo or reach out to collaborate.
Alt Flow
5a. GitHub link not set: Button is greyed out with tooltip 'Repo coming soon'
Use Case 04 – Mobile User Browses Portfolio
Use Case ID
UC-04
Name
Mobile Visitor Navigates Portfolio on Smartphone
Actor
Any Visitor on Mobile Device
Description
A visitor opens the portfolio on a mobile phone and navigates through sections using the hamburger menu.
Preconditions
Website is responsive. Visitor uses Android/iOS phone in portrait mode.
Main Flow
1. Visitor opens portfolio URL on mobile Chrome
2. Hero section renders: name, tagline, CTA buttons visible — no horizontal scroll
3. Visitor taps hamburger icon (top right)
4. Full-screen nav menu slides in with section links
5. Visitor taps 'Achievements' — menu closes, page scrolls to section
6. Achievement cards render in single column, readable on small screen
7. Visitor taps email link — device opens default mail app
Postconditions
Visitor has navigated portfolio successfully on mobile without issues.
Alt Flow
2a. Slow mobile connection: Loading screen shown for max 2s; site loads progressively
4a. Portrait to landscape switch: Layout reflows correctly within 300ms
Use Case 05 – Faculty Evaluates Academic Portfolio
Use Case ID
UC-05
Name
Faculty Member Reviews Student's Academic Profile
Actor
College Faculty / Project Evaluator
Description
A faculty member reviews the portfolio to evaluate a student's academic profile and project work for a course or scholarship nomination.
Preconditions
Education, Projects, and Achievements sections are complete and accurate.
Main Flow
1. Faculty opens portfolio link shared by Gargi
2. Reads About Me — notes CGPA 8.5, 2nd year, PIEMR
3. Navigates to Education — confirms B.Tech CSE (Data Science) details
4. Reviews Projects — reads EduGuide (SIH) and Banking System descriptions
5. Checks Achievements — sees SIH participation, Code Urja coordination, DSA workshop
6. Checks Extracurriculars — GDGoc PIEMR, Science Club
7. Downloads CV for records
Postconditions
Faculty has a complete picture of student's academic and extracurricular profile.
Alt Flow
7a. CV link broken: Faculty uses contact form to request updated CV directly
8. EXTERNAL INTERFACE REQUIREMENTS
8.1  Third-Party Integrations
Service
Purpose
Notes
EmailJS / Formspree
Contact form email delivery
Free tier sufficient; no backend required
Google Fonts (Inter / Poppins)
Typography
Loaded via <link> in HTML head; preconnect for speed
Framer Motion / AOS
Scroll animations
NPM package; lightweight
React Icons / Lucide
Icon library
SVG icons for skills, social, nav
Vercel / Netlify
Hosting & deployment
Auto-deploys from GitHub on push to main branch
Google Analytics (optional)
Visitor tracking
Track section views and CTA clicks
8.2  Recommended Tech Stack
Layer
Technology
Reason
Frontend Framework
React.js (Vite)
Fast, component-based, industry standard
Styling
Tailwind CSS
Utility-first, responsive, no custom CSS needed
Animations
Framer Motion
Smooth scroll and mount animations
Contact Form
EmailJS
Zero-backend email delivery from frontend
Icons
Lucide React
Clean, consistent SVG icon set
Fonts
Google Fonts – Inter
Modern, highly legible, free
Version Control
GitHub
Source code + enables Vercel auto-deploy
Deployment
Vercel
One-click deploy, HTTPS, free tier, custom domain
Analytics
Vercel Analytics
Built-in, privacy-friendly visitor stats
9. ASSUMPTIONS & CONSTRAINTS
9.1  Assumptions
Gargi will provide a high-resolution profile photograph for the Hero and About sections
Gargi will provide an up-to-date PDF resume for the CV download button before launch
GitHub repository URLs for both projects will be provided to the developer before final build
EmailJS / Formspree service account will be set up by the developer using Gargi's email address
All content listed in Section 3 of this document is approved by the client (Gargi Narula) and is final
The website does not require a login system, database, or backend server in v1.0
Custom domain purchase is optional; Vercel-generated URL is acceptable for v1.0
9.2  Constraints
Budget: Zero — all tools, libraries, and hosting must use free tiers
Timeline: Website must be live within 2 weeks of developer starting work
No backend: Contact form must work via EmailJS or Formspree (no Node.js server)
No CMS: All content is static, defined in a data.js config file
Legal: All images used must be royalty-free or owned by Gargi Narula
GitHub repos must be public for 'View Code' links to work for all visitors
10. FUTURE ENHANCEMENTS
v1.1 – Blog Section
Add a simple blog where Gargi can post about tech learnings, hackathon experiences, and tutorials
Use Markdown files or a headless CMS (Contentful / Sanity) for easy content updates without code changes
v1.2 – More Projects
As Gargi completes new Python / Data Science projects, new project cards will be added
Add a project filter (All | Web | C++ | Data Science) for easier browsing
v2.0 – Interactive Features
AI-powered chatbot on portfolio that answers FAQs about Gargi's skills and availability
Live visitor counter or 'Open to Work' status banner that Gargi can toggle
Skills proficiency graph using animated charts (Recharts / Chart.js)
v2.1 – Testimonials
Add a Testimonials section with quotes from professors, hackathon teammates, or club peers
Display as a horizontal scrollable carousel
v2.2 – Internship Updates
When Gargi secures an internship, add a Work Experience section above Projects
Timeline layout showing company, role, duration, and key contributions
Document Sign-Off
Client: Gargi Narula  |  PIEMR, Indore  |  B.Tech CSE (Data Science)  |  2024–2028
This SRS is complete and ready for developer handoff on Antigravity or any web development platform.
garginarula3@gmail.com  |  +91-8817459143  |  linkedin.com/in/gargi-narula-a6bb87381