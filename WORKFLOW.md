# SEG BOSE: Portfolio Workflow

> Full Stack Developer · Freelance Video Editor · Third-Year CSE Student · Chennai, India

This document describes how the portfolio is built and how web and video projects are approached. `index.html` is the reference for everything stated about the site.

| Label | Meaning |
|---|---|
| **Implemented** | Present in the code of `index.html` |
| **Displayed** | Stated on the portfolio as a skill, service or claim |
| **Recommended** | A working standard or next step that the HTML cannot verify |

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Portfolio Goals and Vision](#2-portfolio-goals-and-vision)
3. [Professional Identity](#3-professional-identity)
4. [Website Section Breakdown](#4-website-section-breakdown)
5. [Frontend Technology Stack](#5-frontend-technology-stack)
6. [Skills and Tools](#6-skills-and-tools)
7. [Website Design Workflow](#7-website-design-workflow)
8. [UI/UX Development Workflow](#8-uiux-development-workflow)
9. [Animation and Interaction Workflow](#9-animation-and-interaction-workflow)
10. [Web Development Project Workflow](#10-web-development-project-workflow)
11. [Video Editing Workflow](#11-video-editing-workflow)
12. [Media and Asset Management](#12-media-and-asset-management)
13. [Quality Assurance](#13-quality-assurance)
14. [Performance and Optimization](#14-performance-and-optimization)
15. [SEO and Accessibility](#15-seo-and-accessibility)
16. [GitHub Version Control Workflow](#16-github-version-control-workflow)
17. [Deployment Workflow](#17-deployment-workflow)
18. [Future Development Roadmap](#18-future-development-roadmap)

## 1. Project Overview

A single-page portfolio that presents two disciplines, full stack web development and cinematic video editing, under one identity.

| Item | Detail |
|---|---|
| Page title | SEG BOSE — Full Stack Developer & Video Editor |
| Architecture | One static HTML file with inline CSS and JavaScript |
| Backend / database / auth | None in this file |
| Theme | Dark, violet-to-blue gradient, glassmorphism |
| Status badge | Available for freelance |

## 2. Portfolio Goals and Vision

- Present development and editing as complementary crafts: timing informs motion design, and logic informs edit structure.
- Win freelance web and video work, and attract internship opportunities.
- Show work through featured projects, a showreel section and testimonials.
- Make contact easy, with a stated reply time of within 24 hours.

## 3. Professional Identity

| Role | Focus (Displayed) |
|---|---|
| Full Stack Developer | React, Next.js, TypeScript, Node.js, MongoDB |
| Freelance Video Editor | Cinematic edits, YouTube long-form, reels, promotional work |
| CSE Student (3rd year) | Data structures, algorithms, systems thinking |
| Problem Solver | Treats each brief, code or cut, as a problem worth solving well |

**Headline figures on the site:** 3+ years editing · 20+ projects · 100% client satisfaction · ongoing learning.

## 4. Website Section Breakdown

| # | Section (`id`) | Content | Behaviour (Implemented) |
|---|---|---|---|
| — | Loader | Name mark and progress bar | Hides 900 ms after page load |
| — | Header and mobile menu | Logo, navigation, availability badge, Resume button | Header restyles on scroll; slide-in menu at 860 px and below |
| 1 | Hero (`hero`) | Headline, introduction, calls to action, "SB" profile card | Developer / Editor mode toggle |
| 2 | About (`about`) | Identity pills, both disciplines, two statistics | Scroll reveal |
| 3 | Skills (`skills`) | Five skill groups with percentages | Bars animate in view |
| 4 | Experience (`timeline`) | Freelance editing, web development, CSE degree | Scroll reveal |
| 5 | Projects (`projects`) | Four featured projects | Category filter |
| 6 | Video (`video`) | Showreel panel (labelled 01:42) and six categories | Visual placeholders; no playback |
| 7 | Services (`services`) | Web development and video editing lists | Scroll reveal |
| 8 | Why Work With Me (`why`) | Eight working strengths | Scroll reveal |
| 9 | Testimonials (`testimonials`) | Four client quotes | Auto-advancing carousel with dots |
| 10 | Stats band (`stats-band`) | Years, projects, satisfaction, learning | Animated counters |
| 11 | Contact (`contact`) | Form, email, social links | Form shows a preview notice only |
| — | Footer and back to top | Copyright and role line | Button appears after 700 px of scroll |

### Featured Projects (as described on the site)

| Project | Category | Summary | Listed stack |
|---|---|---|---|
| Modern SaaS Website | SaaS | B2B marketing site with animated pricing and feature walkthrough | Next.js, TypeScript, Tailwind, Framer Motion |
| AI Web Application | AI | Chat interface over an LLM API with streaming, saved threads, rate limiting | React, Node.js, Express, MongoDB |
| Portfolio Website | Portfolio | Earlier personal site exploring glassmorphism and scroll motion | React, Framer Motion, Tailwind |
| Task Management App | App | Kanban boards, real-time sync, team workspaces, REST API | Next.js, Firebase, TypeScript |

> Project source and demo links are currently placeholders (`#`).

### Services

| Web Development | Video Editing |
|---|---|
| Responsive websites | YouTube editing |
| Landing pages | Instagram Reels |
| Portfolio websites | TikTok videos |
| Business websites | Commercial ads |
| React applications | Gaming highlights |
| Full stack applications | Vlogs |
| | Podcast editing |

## 5. Frontend Technology Stack

### Implemented in this website

| Technology | Use |
|---|---|
| HTML5 | Semantic `header`, `nav`, `section`, `footer`, `form` |
| CSS3 | Custom properties, Grid, Flexbox, `clamp()`, keyframes, `backdrop-filter`, media queries |
| Vanilla JavaScript | Interactions, `IntersectionObserver`, `requestAnimationFrame` |
| Lucide 0.383.0 (jsDelivr) | Icons |
| Google Fonts | Bricolage Grotesque (display), Inter (body), JetBrains Mono (labels) |

React, Next.js, TypeScript, Tailwind CSS and Framer Motion appear as **skills and project technologies**. They are not used to build this page.

## 6. Skills and Tools

Percentages are the self-rated values printed on the portfolio.

| Group | Skills (Displayed) |
|---|---|
| Frontend | HTML/CSS 95% · JavaScript/TypeScript 90% · React 92% · Next.js 88% · Tailwind CSS 93% |
| Backend | Node.js/Express 85% · MongoDB 82% · Firebase 80% · REST APIs 88% |
| Programming | C++ 84% · Java 78% · Python 80% |
| Tools | Git & GitHub 90% · VS Code 95% · Figma 75% |
| Video Editing | Premiere Pro 96% · After Effects 85% · DaVinci Resolve 82% · CapCut 90% · Photoshop 80% |

## 7. Website Design Workflow

**Recommended** process for changes to the design.

1. **Define the message:** two disciplines, one standard.
2. **Plan the story:** identity → skills → experience → proof → services → contact.
3. **Wireframe in Figma,** mobile and desktop.
4. **Apply the existing design tokens** before adding new values.
5. **Prototype motion** only where it supports the content.
6. **Review** against the checklist in [Quality Assurance](#13-quality-assurance).

### Design tokens (Implemented)

| Token | Value | Role |
|---|---|---|
| `--bg` | `#08080c` | Page background |
| `--text` | `#f3f3f6` | Primary text |
| `--violet` | `#8b6bff` | Primary accent |
| `--blue` | `#4c8dff` | Secondary accent |
| `--grad` | 120° violet to blue | Buttons, highlights, progress bar |

## 8. UI/UX Development Workflow

**Implemented patterns**

- Consistent section structure: eyebrow label, title, supporting text.
- Glass cards, gradient accents, background grid and blurred colour shapes.
- Layouts that adapt through breakpoints between 520 px and 960 px.
- Custom cursor on wide screens, standard cursor at 900 px and below.

**Recommended steps for each new component**

- [ ] Sketch it in Figma
- [ ] Build semantic markup first
- [ ] Style with existing tokens and classes
- [ ] Add hover and keyboard focus states
- [ ] Check mobile, tablet and desktop widths

## 9. Animation and Interaction Workflow

### Implemented

| Interaction | Method |
|---|---|
| Loader, floating chips, background shapes, status pulse | CSS keyframes and transitions |
| Section reveals | `IntersectionObserver` adds `.in` |
| Skill bars and counters | Observer-triggered width and number animation |
| Cursor dot, ring and glow | `mousemove` with eased `requestAnimationFrame` follow |
| Magnetic buttons | Pointer-based `transform` |
| Scroll progress, header state, back to top | Scroll listener |
| Project filter | `data-filter` matched to `data-cat` |
| Testimonial carousel | 4.5 s interval, dot controls, pauses on hover |
| Developer / Editor toggle | Changes label state and the two accent variables |
| Reduced motion | CSS `prefers-reduced-motion` rule |

### Recommended process

1. State what the motion communicates.
2. Prefer `transform` and `opacity`.
3. Provide a reduced-motion alternative in both CSS and JavaScript.
4. Test on a low-end phone.

## 10. Web Development Project Workflow

**Recommended** standard for client and personal projects.

`Planning → Structure → UI/UX Design → Frontend → Backend → Animation → Testing → Optimization → Deployment`

| Stage | Activities | Tools | Output |
|---|---|---|---|
| Planning | Goals, audience, scope, timeline | GitHub | Written brief |
| Structure | Pages, user flows, data needs | Figma | Sitemap |
| UI/UX Design | Wireframes, visual system | Figma | Approved design |
| Frontend | Responsive, reusable components | VS Code, HTML/CSS, JavaScript/TypeScript, React, Next.js, Tailwind CSS | Working interface |
| Backend (if needed) | APIs, data, authentication | Node.js, Express, MongoDB, Firebase, REST | Tested endpoints |
| Animation | Purposeful motion | CSS, Framer Motion | Interaction layer |
| Testing | Devices, browsers, forms, errors | Browser DevTools | Issue list resolved |
| Optimization | Assets, load time, accessibility | Lighthouse | Audit report |
| Deployment | Release, verify, hand off | Git, GitHub, chosen host | Live site and documentation |

**Definition of done**

- [ ] Scope in the brief is delivered
- [ ] Code is readable, reusable and documented
- [ ] Responsive and keyboard-usable
- [ ] No secrets in the repository
- [ ] Client has the handover notes

## 11. Video Editing Workflow

**Recommended** standard, using the software listed on the portfolio.

`Client Brief → Footage Organization → Rough Cut → Fine Cut → Sound Design → Color Grading → Motion Graphics → Final Review → Export → Client Delivery`

| Stage | Activities | Software | Exit check |
|---|---|---|---|
| Client Brief | Platform, audience, length, references, deadline, revision rounds | Shared document | Client confirms scope |
| Footage Organization | Back up, rename, sort into bins | Premiere Pro | All media online and backed up |
| Rough Cut | Select takes, build the story | Premiere Pro, CapCut for quick short-form | Structure approved |
| Fine Cut | Pacing, transitions, trims | Premiere Pro | Picture locked |
| Sound Design | Dialogue cleanup, music, effects, levels | Premiere Pro or DaVinci Resolve | Clear dialogue, no clipping |
| Color Grading | Correct, match shots, apply look | DaVinci Resolve | Consistent across scenes |
| Motion Graphics | Titles, lower thirds, animation, thumbnails | After Effects, Photoshop | Spelling and branding checked |
| Final Review | Full playback, client feedback | — | Written sign-off |
| Export | Platform-specific render | Editing software in use | File plays correctly end to end |
| Client Delivery | Share final files and agreed extras | Cloud storage | Client confirms receipt |

### Suggested export presets

| Format | Frame | Codec |
|---|---|---|
| YouTube long-form | 1920×1080 or 3840×2160 (16:9) | H.264, AAC audio |
| Reels / TikTok | 1080×1920 (9:16) | H.264, AAC audio |
| Commercial ads | Per the ad platform's specification | Per the specification |

## 12. Media and Asset Management

**Current state:** the page has no image or video files. The avatar uses initials, project cards use numbers, and video cards are styled placeholders.

**Recommended** repository layout when assets are added:

```text
/
├── index.html
├── WORKFLOW.md
└── assets/
    ├── images/
    ├── thumbnails/
    ├── resume/
    └── video/        # short previews only
```

**Recommended** layout for each editing project (kept outside this repository):

```text
client-project/
├── 01_brief/
├── 02_footage/
├── 03_audio/
├── 04_graphics/
├── 05_project-files/
├── 06_exports/
└── 07_delivery/
```

- Use lowercase, hyphenated file names.
- Host full videos on a video platform and embed them.
- Keep two backups of client footage, one off-site.
- Publish client work only with permission.

## 13. Quality Assurance

### Open items found in `index.html`

- [ ] Resume button shows a placeholder alert; link a resume PDF
- [ ] GitHub and Live Demo links on all four projects are `#`
- [ ] GitHub, LinkedIn, Instagram and YouTube contact links are `#`
- [ ] Contact form does not send messages
- [ ] Showreel and six video cards do not play anything
- [ ] Footer says "Built with Next.js", but this file is plain HTML, CSS and JavaScript
- [ ] Twelve skill bars do not match their printed percentages (for example, React prints 92% and fills 58%)
- [ ] Mobile menu covers its own toggle button, so it closes only by choosing a link
- [ ] Testimonial autoplay does not resume after hover
- [ ] "Vlogges" should read "Vlogs" (Experience and Services)
- [ ] Desktop navigation omits Experience and Testimonials

### Release checklist (Recommended)

- [ ] Every link and button works
- [ ] Layout checked at phone, tablet and desktop widths
- [ ] Tested in Chrome, Firefox, Edge and Safari
- [ ] No console errors
- [ ] Contact email address receives mail
- [ ] Figures and testimonials are current and approved for publication

## 14. Performance and Optimization

**Implemented**

- Single HTML document with no framework or build step.
- Font preconnect and `display=swap`.
- Scroll reveals that stop observing after they run.

**Recommended**

- [ ] Run Lighthouse and record a baseline
- [ ] Add `defer` to the icon script and adjust the inline script to match
- [ ] Stop the cursor animation loop on touch and narrow screens
- [ ] Mark the scroll listener as passive
- [ ] Load only the font weights in use
- [ ] Compress images and lazy-load embeds when added

## 15. SEO and Accessibility

| Area | Implemented | Recommended |
|---|---|---|
| Metadata | Title, description, viewport, `lang="en"` | Open Graph tags, favicon, canonical URL |
| Structure | Headings, `header`, `nav`, `section`, `footer` | Add a `main` landmark and check heading order |
| Forms | Labelled fields, required validation | Announce the form status with `aria-live` |
| Keyboard | Focus outlines; toggle works with Enter and Space | Make carousel dots focusable; add a skip link |
| Menu | `aria-label` on the toggle | Add `aria-expanded` and Escape to close |
| Motion | CSS reduced-motion rule | Also stop carousel autoplay and cursor effects |
| Contrast | Dark theme | Check faint text (`#616170`) against WCAG AA |
| Search | — | Add `Person` structured data and a sitemap |

## 16. GitHub Version Control Workflow

**Recommended.** Git and GitHub are listed skills; the HTML does not show this repository's history or settings.

1. Keep `main` releasable.
2. Branch for each change: `feature/…`, `fix/…`, `docs/…`.
3. Commit small, related changes with clear messages.
4. Open a pull request and review the diff.
5. Merge, then delete the branch.

```bash
git switch -c fix/skill-bar-widths
git add index.html
git commit -m "fix: match skill bar widths to labels"
git push -u origin fix/skill-bar-widths
```

## 17. Deployment Workflow

**Recommended.** No deployment service is identified in `index.html`. As a static page, it can run on GitHub Pages, Netlify or Vercel.

Example with GitHub Pages:

1. Confirm `index.html` is in the repository root.
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**, then `main` and `/ (root)`.
4. Open the published URL and run the release checklist.
5. If a release breaks the site, revert the commit and push.

## 18. Future Development Roadmap

**Recommended** priorities.

| Phase | Focus | Tasks |
|---|---|---|
| 1 | Fix | Resolve the [open items](#13-quality-assurance) |
| 2 | Prove | Add real project links, screenshots, showreel and video samples |
| 3 | Connect | Add a form service or serverless function, with spam protection |
| 4 | Polish | Complete the SEO, accessibility and performance work |
| 5 | Grow | Add project case studies and before-and-after edit breakdowns |

---

**SEG BOSE** · Developer and Editor · [s.bose1705@gmail.com](mailto:s.bose1705@gmail.com)
