# Example Prompt: Liquid Glass Resume Website

Copy and paste the prompt below into your AI coding agent **inside a brand-new project folder** (for example, `software_dev/my-resume-website/`) after dropping your resume file (`.pdf`, `.docx`, `.txt`, or `.md`)—and optionally a headshot photo—into that folder.

---

```text
Act as a senior frontend engineer and expert UI/UX designer. Build a modern, responsive, single-page resume and portfolio website for me using the resume file in this folder, styled with Apple's latest Liquid Glass design language, and serve it live on localhost so I can preview it immediately.

## 1. Read My Resume First (No Made-Up Content)
- Look in this folder for my resume file (.pdf, .docx, .md, or .txt) and extract all details accurately. If no resume file is present yet, pause and ask me to add one before building.
- Never invent jobs, dates, metrics, degrees, projects, or social links. Only include sections that have real data in my resume (skip or adapt sections like Projects or Publications if my resume does not include them).
- If I included a profile photo in this folder (.jpg, .png, .webp), use it as a circular headshot in the header; otherwise, render a clean initials monogram badge and tell me how to drop in a photo later.

## 2. Page Structure & Features
Model the layout after a clean, scannable executive/technical resume layout:
- **Floating Liquid Glass Navigation Bar:** Sticky top capsule/pill bar with my name/monogram, smooth-scroll section links (Summary, Skills, Experience, Education, Projects), an adaptive Light/Dark mode toggle, and a Print / Save PDF button.
- **Hero / Profile Header:** Profile photo (or monogram), full name, professional headline/role, current affiliation or focus line, clean icon-labeled contact items (only what is on my resume), and pill-shaped links to my external profiles (e.g., LinkedIn, GitHub, portfolio).
- **Professional Summary Card:** Full-width readable summary highlighting my core value and focus.
- **Categorized Skills Card:** Responsive multi-column grid (up to 3 columns on desktop) grouping my skills logically by category based on my field.
- **Two-Column Main Grid on Desktop (stacked cleanly on mobile):**
  - **Left Column — Experience:** Chronological timeline with subtle left accent borders (stronger accent for current/most recent role, muted border for prior roles), date ranges with calendar icons, role titles, organizations, concise impact bullets, and compact tag pills for key skills/tools used in each role. If I have more than 3 roles, group older roles inside a smoothly animated, collapsible **"Earlier Experience"** toggle (collapsed by default) to keep the page uncluttered.
  - **Right Column — Education & Projects:**
    - **Education Card:** Timeline entries with dates, degree/honors, institution, focus areas, and notable research or achievements when present.
    - **Projects / Highlights Card:** Project or portfolio entries with concise impact summaries and pill-shaped external links (GitHub, live demos, papers, or slides) when present.

## 3. Apple Liquid Glass Design System & Expert UI/UX Craft
Apply Apple's Liquid Glass principles faithfully rather than slapping muddy blur on every box:
- **Functional Layer vs. Content Layer Separation:** Reserve true translucent Liquid Glass surfaces primarily for floating navigation, toolbars, interactive pill controls, badges, and floating action chips so scrolling content visibly glides beneath the glass layer. Keep reading/content cards crisp, airy, and ultra-legible—never stack glass-on-glass or reduce body text contrast.
- **Optical Glass Details:** Craft multi-layered translucency (`backdrop-filter: blur(...) saturate(...)`), delicate 1px directional specular edge highlights (catching light along the top-left rim), soft ambient depth shadows, concentric rounded geometry (harmonious squircle/capsule radii across nested elements), and a subtle, calm ambient background gradient so the glass subtly refracts light without competing with typography.
- **Typography & Spacing:** Use an Apple-inspired system font stack (`-apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", system-ui, sans-serif`), crisp typographic hierarchy, balanced measure, and generous breathing room.
- **Micro-Interactions & Accessibility:**
  - Smooth, physics-inspired transitions for the floating nav active state, hover highlights, and the collapsible "Earlier Experience" accordion.
  - Full adaptive Light Mode and Dark Mode (defaulting to my OS preference) with WCAG AA+ contrast in both themes.
  - Full keyboard accessibility, `prefers-reduced-motion` and `prefers-reduced-transparency` fallbacks, and clean `@media print` CSS so printing or exporting to PDF produces a crisp resume.

## 4. Technical Setup & Localhost Preview
- Keep the stack clean, lightweight, and easy for a beginner to maintain (use Vite + React/TypeScript or clean semantic HTML/CSS/JS—whichever works cleanly with the tools installed on my machine, with zero unnecessary backend complexity).
- Keep my resume source file out of public deployment bundles if it contains private notes, and remind me to review sensitive contact info (like phone number or street address) before ever publishing the site publicly.
- Start a local development server on `localhost` (for example `http://localhost:5173` or `http://localhost:8000`), verify the site builds and loads cleanly with zero errors, and give me:
  1. The exact `http://localhost:<port>` URL to click and open in my browser.
  2. A brief summary of what you built and any resume items you had questions about.
  3. How to stop the server (`Ctrl + C`) and ask you for design or content tweaks.
```
