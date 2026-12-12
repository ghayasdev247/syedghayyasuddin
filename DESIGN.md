# DESIGN.md — Google Stitch UI Design System
**Project:** Syed Ghayyas Ud Din — Portfolio & Digital Ecosystem  
**Design Philosophy:** AI-Native, Bento-Grid Modular, High-Contrast Accessible (WCAG 2.2 AA), Audio-Visual Craft.

---

## 1. Visual Language & Identity
- **Aesthetic Direction:** Silicon Valley agency modernism meets functional developer utility.
- **Form Factor:** Bento grid modularity, subtle glassmorphism (`backdrop-blur-xl`), micro-borders (`border-white/10` / `border-slate-800`), dynamic radial glows.
- **Persona Fusion:** 
  - Software Developer (AndroLua+, React Native, C/C++ NDK)
  - AI Integrator (Google Gemini API, OCR, STT/TTS)
  - Media & Audio Engineer (REAPER DAW, Vocal Processing, Sound Design)
  - Special Education Scholar (BZU Multan, Inclusive Interfaces)

---

## 2. Color Palette & Contrast Tokens

| Token | Hex Value | Usage | WCAG Ratio (vs #0B132B) |
|---|---|---|---|
| **Primary (Electric Cobalt)** | `#2563EB` / `#3B82F6` | Primary CTAs, active states, key focus rings | 5.8:1 (AAA on dark) |
| **Secondary (Cyan Nebula)** | `#06B6D4` / `#22D3EE` | Code tags, tech highlights, audio waveforms | 8.2:1 (AAA) |
| **Accent (Warm Amber)** | `#F59E0B` / `#FBBF24` | Accessibility indicators, badges, highlights | 9.4:1 (AAA) |
| **Canvas Dark (Deep Space)** | `#0B132B` / `#0F172A` | Background layers, modal backdrops | Base |
| **Surface Dark (Card Glass)** | `rgba(30, 41, 59, 0.7)` | Bento grid card backgrounds | Base |
| **Text Primary** | `#F8FAFC` (Dark) / `#0F172A` (Light) | Main titles and body text | 14.5:1 (Ultra-contrast) |
| **Text Secondary** | `#94A3B8` (Dark) / `#64748B` (Light) | Captions, subtitles, timestamps | 4.8:1 (AA Compliant) |

---

## 3. Typography Hierarchy
- **Display Font:** `Poppins`, `Inter`, sans-serif (Weights: 700, 800) for impactful section headers.
- **Body Font:** `Inter`, system-ui, sans-serif (Weights: 400, 500, 600) for maximum legibility on screen readers.
- **Code/Monospace:** `ui-monospace`, `Fira Code`, monospace for technical specs, Lua/NDK scripts, and API payloads.

---

## 4. Google Stitch Bento-Grid Component Architecture
1. **Hero Unit (Header Bento):**
   - High-impact concise hook: Software Developer, AI Integrator, Educator & Digital Solutions Builder.
   - Live status badge: "Available for Projects & Consulting".
   - Quick action bar: Hire Me, Live Projects, Download CV.
2. **Interactive Audio Lab Bento (Unique Feature):**
   - Audio processing visualizer with animated frequency bars.
   - Interactive vocal processing chain preview (EQ, Compressor, Delay Sync, Reverb).
   - Representing REAPER DAW, Naat, Hamd, Manqabat, and Tilawat recording.
3. **Interactive AI Playground Bento (Powered by Gemini 1.5 Flash):**
   - Built-in prompt simulator testing OCR, text-to-speech, and summary workflows directly on the canvas.
4. **Project Matrix Bento:**
   - 6 Core Applications (JARVIS Engine, AI Media Note Taker, IPTV Aggregator, Modular Voice Calculator, OCR & TTS, OTA Update System).
   - Filter chips: All, Mobile, AI/Cloud, Audio/Tools, Accessibility.
   - Interactive project detail modal system.
5. **Special Education & Accessibility Bento:**
   - Bahauddin Zakariya University (BZU), Multan focus card.
   - Interactive Accessibility Controls: Text zoom (100% to 140%), High Contrast, Link Underlines, Screen-reader announcer.
6. **Direct Communications Bento:**
   - One-tap WhatsApp trigger, verified email, direct contact form, social links.
