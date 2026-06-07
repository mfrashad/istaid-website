# ISTAID Center Website

Official website for **ISTAID Center** (Islamic Thought and Information for Da'wah) — a center for Islamic education and da'wah based in Medan, Indonesia.

🌐 **Live site:** [istaidcenter.com](https://istaidcenter.com)

## About

ISTAID Center is dedicated to forming high-quality Muslim generations through Islamic education programs. The website showcases the center's programs, publications, gallery of activities, and contact information.

### Sections

- **Beranda** — Hero with mission statement and quick contact (WhatsApp)
- **Tentang** — About the organization
- **Program** — Education programs: Tahfiz (30 juz), Tadabbur Al-Quran, and Pendidikan Kader Ulama
- **Publikasi** — Da'wah publications and content
- **Galeri** — Photo gallery of events and activities (500+ images)
- **Kontak** — Contact information

## Tech Stack

- **HTML/CSS/JS** — Single-page static site (`index.html`)
- **Tailwind CSS** — Utility-first styling (via CDN)
- **Vite + React + TypeScript** — Scaffolding (available for future component migration)
- **Deployed on** [Vercel](https://vercel.com)

## Getting Started

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build
```

The main site content lives in `index.html`. The `src/` directory contains a React/Vite scaffold ready for component-based development.

## Project Structure

```
├── index.html          # Main website (all content)
├── public/
│   ├── js/
│   │   └── gallery-data.js   # Gallery album/image data
│   └── istaid_images/        # Event photos (500+ images)
├── src/                # React/Vite scaffold
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── tailwind.config.js
├── vite.config.ts
└── package.json
```

## License

[MIT](LICENSE)
