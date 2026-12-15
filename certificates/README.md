# Portfolio Data, Images & Certificates Guide

All portfolio content is managed in `public/portfolio.json`.

You can provide either:
1. **GitHub URLs** (both `https://github.com/user/repo/blob/main/...` and `https://raw.githubusercontent.com/...` are supported automatically), or
2. **Local static paths** placed inside `public/` (e.g., `/profile.jpg`, `/resume.pdf`, `/certificates/corezen.pdf`).

### Example Certificate Entry (Experience or Highlights)
```json
"certificate": {
  "title": "AI Developer Internship Certificate",
  "issuer": "Corezen Infotech Private Limited",
  "date": "August 2026",
  "url": "https://github.com/JAGAN-KARTHICK-A/my-assets/blob/main/corezen-cert.pdf"
}
```
