# Syed Ghiyas Ud Din - Premium Accessible Personal Portfolio

An ultra-modern, responsive, and WCAG 2.2 AA fully accessible personal portfolio website built for **Syed Ghiyas Ud Din** — AI Educator, Head of IT Department, Prompt Engineer, Accessibility Advocate, and Technology Trainer in Pakistan.

Now featuring direct **Google AI Studio (Gemini 1.5 Flash API)** integration and **Firebase / Google Cloud free web hosting** support.

---

## 🤖 Google AI Studio (`aistudio.google.com`) Integration

This portfolio comes equipped with a live **Google AI Studio Chatbot Assistant** ([GeminiPromptAssistant.tsx](file:///c:/Users/ghais/Documents/my%20web/components/GeminiPromptAssistant.tsx)).

### How to configure Google AI Studio API Key:

1. Visit [aistudio.google.com](https://aistudio.google.com) and sign in with your Google Account.
2. Click **Get API key** > **Create API key in new project**.
3. Create a `.env.local` file in the root directory:
   ```env
   NEXT_PUBLIC_GEMINI_API_KEY=your_google_ai_studio_api_key_here
   ```
4. Visitors can also input their own key directly into the floating chatbot on the website!

---

## 🌐 Google Free Web Hosting (Firebase Hosting & GitHub Pages)

### Option 1: Deploying to Google Firebase Hosting (Free Tier)
Firebase is Google's free web hosting platform under the Google Developer Ecosystem.

1. Install Firebase CLI:
   ```bash
   npm install -g firebase-tools
   ```
2. Login to Google:
   ```bash
   firebase login
   ```
3. Build & Deploy your project:
   ```bash
   npm run build
   firebase deploy
   ```
Your portfolio will be live for free on a `*.web.app` / `*.firebaseapp.com` Google domain!

### Option 2: Deploying to GitHub Pages (Automated CI/CD)
1. Push this project to GitHub.
2. Go to **Settings** > **Pages** > Select **GitHub Actions**.
3. The included `.github/workflows/deploy.yml` will automatically build and publish your portfolio.

---

## 🌟 Features & 14 Sections Summary

- **Accessibility**: Floating WCAG Toolbar, High Contrast, Dyslexic Font, Text Scaling, Screen-Reader live region announcer, Skip to main content link.
- **Bilingual**: English & Urdu toggle with native RTL layout.
- **14 Sections**: Hero, About, Skills, Services, Experience, Education, Certifications, Projects, YouTube, Testimonials, Blog, Stats, Contact, Footer.
- **SEO & PWA**: JSON-LD Schema.org, OpenGraph, Twitter Cards, `sitemap.xml`, `robots.txt`, and `manifest.json`.
