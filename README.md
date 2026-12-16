# BrightPath Math & SAT Tutoring

Static single-page business website for **BrightPath Math & SAT Tutoring**, built for high school students (Grades 9–12) and their parents.

## Business Overview

- **Tagline:** Calm, structured 1-on-1 math coaching that turns test anxiety into measurable confidence.
- **Target Customers:** Parents of high school students (Grades 9–12) preparing for Algebra II, Pre-Calculus, or the Digital SAT.
- **Hours:** Tue–Sat, 3:30 PM – 8:00 PM
- **Locations:** Online via Zoom & Oakwood Public Library study rooms
- **Contact Email:** `hello@brightpathtutoring.example`

## Core Tutoring Offerings

1. **Free 20-Minute Diagnostic Call (`$0`):** Review recent quiz or PSAT scores and build a realistic 8-week study roadmap.
2. **Weekly 1-on-1 Coaching (`$75 / hour`):** Custom practice sets, step-by-step problem breakdowns, and parent progress notes after every session.
3. **8-Session SAT Math Sprint (`$540 package`):** Timed Desmos calculator strategies, error-log tracking, and two full mock section reviews.
4. **Home Visit Tutoring (`Variable rate`):** In-home 1-on-1 math or Digital SAT coaching tailored to your student’s schedule, including written parent progress notes after every session.

## Design & Technical Features

- **Color Palette:** Dark navy (`#1e3a5f`, `#162c49` hover) for headings and primary CTA buttons, crisp off-white background (`#f8fafc`), and amber accents (`#d97706` / `#b45309`).
- **Responsive Layout:** Single-column mobile layout (`375px+` with zero horizontal scroll), a 2×2 offerings grid and 2-column testimonials grid at `768px+`, and `44px+` accessible touch targets on buttons and links.
- **SEO & Link Previews:** Configured `<title>`, `<meta name="description">`, and Open Graph tags (`og:title`, `og:description`, `og:url`, `og:image`).
- **Static Contact Form:** Powered by [Web3Forms](https://web3forms.com) (`access_key`, `botcheck` honeypot, and async `fetch` handler) capturing parent/student name, email, student grade level, target subject, program/topic, and recent scores/goals.

## Setup & Usage

1. Open `index.html` directly in a browser, or deploy the repository via GitHub Pages from the `main` branch.
2. To enable live email submissions, get a free access key from [web3forms.com](https://web3forms.com) and replace `YOUR_WEB3FORMS_ACCESS_KEY` in `index.html`.

## Repository Files

- `index.html` — Complete static single-page website (HTML, CSS, and Web3Forms submission script)
- `SPEC.md` — Business specification and copy requirements
- `README.md` — Project overview and setup documentation
