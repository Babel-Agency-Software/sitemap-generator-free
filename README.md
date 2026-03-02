<div align="center">

![Sitemap Generator Banner](banner.png)

# 🗺️ Sitemap Generator

**Ücretsiz, tarayıcı tabanlı XML sitemap oluşturucu — sunucu gerektirmez, backend yok.**  
**Free browser-based XML sitemap generator — no server, no backend, no installation.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![No Backend](https://img.shields.io/badge/Backend-None-success)](https://github.com/Babel-Agency-Software/sitemap-generator-free)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen)](https://github.com/Babel-Agency-Software/sitemap-generator-free)
[![by Babel Agency](https://img.shields.io/badge/by-Babel%20Agency-6366f1?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyQzYuNDggMiAyIDYuNDggMiAxMnM0LjQ4IDEwIDEwIDEwIDEwLTQuNDggMTAtMTBTMTcuNTIgMiAxMiAyem0tMSAxNEg5VjhIMTF2OHptNCAwaC0yVjhoMnY4eiIvPjwvc3ZnPg==&logoColor=white)](https://babel.com.tr)

</div>

---

## 🛡️ Safety First

> **All crawling is performed entirely in the user's browser.**  
> Our servers never send a single request to your target domain. Every fetch originates from your own IP address via your browser — no proxies, no backend crawlers.

---

## ✨ Features

| Feature | Detail |
|---|---|
| 🌐 **Client-side crawling** | 100% browser-based — Fetch API, DOMParser |
| 🌙 **Dark / Light mode** | Instant theme toggle with CSS variables |
| 📊 **Live progress** | Real-time progress bar, ETA, speed (URL/s), elapsed time |
| 🖼️ **Image sitemap** | Extracts `<img>`, `srcset`, CSS `background-image` |
| 🎬 **Video sitemap** | Extracts `<video>` and embedded sources |
| 🌍 **Hreflang support** | Detects `<link rel="alternate" hreflang>` tags |
| 🔗 **Canonical tracking** | Follows and logs canonical redirect chains |
| 🤖 **robots.txt** | Parses and respects `Disallow` rules |
| 🚫 **CORS feedback** | Counts and logs CORS/network errors per URL |
| ⚙️ **Settings panel** | Max URLs, concurrency, timeout, SEO params |
| 📋 **Export** | Download `sitemap.xml` or copy to clipboard |
| 🔍 **XML preview** | Collapsible syntax-highlighted preview |
| ⏸️ **Stop/Resume** | Cancel crawl at any point |

---

## 🚀 Quick Start

Kurulum gerekmez — dosyayı tarayıcınızda açmanız yeterli:  
No installation required. Just open the file in your browser:

```bash
git clone https://github.com/Babel-Agency-Software/sitemap-generator-free.git
cd sitemap-generator-free
# Open index.html in your browser
start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux
```

Or deploy directly to any static hosting (GitHub Pages, Netlify, Vercel, Cloudflare Pages).

---

## 🖥️ Usage

1. **Enter a URL** — type or paste the target website URL (e.g. `https://example.com`)
2. **Configure options** — choose depth, subdomains, images, videos, hreflang, canonical checking
3. **Advanced settings** — set max URLs (default 2,000), concurrency (1–8), timeout, and SEO params
4. **Click "Tara"** — the crawl begins in your browser
5. **Export** — download `sitemap.xml` or copy to clipboard when done

---

## ⚙️ Options Reference

### Crawl Options
| Option | Default | Description |
|---|---|---|
| Subdomain dahil | ✅ On | Follow links to subdomains (e.g. `blog.example.com`) |
| Görseller | ✅ On | Include `<image:image>` in XML output |
| Videolar | ✅ On | Include `<video:video>` in XML output |
| robots.txt | ✅ On | Parse and respect `robots.txt` disallow rules |
| Hreflang | ✅ On | Detect alternate language links |
| Canonical | ✅ On | Follow canonical URLs and skip duplicates |
| SEO params | ⬜ Off | Allow query params like `?tag=`, `?category=` |
| Derinlik | 3 | Maximum crawl depth from the root |

### Advanced Settings
| Setting | Default | Range |
|---|---|---|
| Max URLs | 2,000 | 100 – 50,000 |
| Concurrency | 3 | 1 – 8 |
| Timeout | 12,000 ms | 3,000 – 30,000 ms |
| SEO Params | tag, category, lang | Comma-separated list |

---

## 📄 XML Output Format

Generated XML is fully valid per [Google Sitemap Protocol](https://www.sitemaps.org/protocol.html):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset
  xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
  xmlns:image="http://www.google.com/schemas/sitemap-image/1.1"
  xmlns:video="http://www.google.com/schemas/sitemap-video/1.1"
  xmlns:xhtml="http://www.w3.org/1999/xhtml"
  xmlns:news="http://www.google.com/schemas/sitemap-news/0.9"
>
  <url>
    <loc>https://example.com/page</loc>
    <lastmod>2026-03-02</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
    <xhtml:link rel="alternate" hreflang="en" href="https://example.com/en/page" />
    <image:image>
      <image:loc>https://example.com/image.jpg</image:loc>
    </image:image>
  </url>
</urlset>
```

---

## 🏗️ Project Structure

```
sitemap-generator-free/
├── index.html      # Single-file app (HTML + CSS + JS)
├── banner.png      # README banner
├── example.xml     # Sample sitemap output
├── .gitignore
└── README.md
```

---

## 🔒 Security & Privacy

- ✅ Zero backend — no data sent to any server
- ✅ UTM / tracking parameters (`utm_source`, `gclid`, `fbclid`) are automatically stripped
- ✅ Max URL and concurrency limits prevent abuse
- ✅ Graceful CORS error handling — no crashes, just logged skips
- ✅ Input sanitized before use
- ✅ `robots.txt` respected by default

---

## 🌐 Browser Compatibility

| Browser | Support |
|---|---|
| Chrome / Edge 90+ | ✅ Full |
| Firefox 90+ | ✅ Full |
| Safari 15+ | ✅ Full |
| Opera 76+ | ✅ Full |

> **Note:** CORS restrictions apply. Pages that send `Access-Control-Allow-Origin` headers will work. Many third-party sites restrict cross-origin fetches — these URLs are counted and logged but not crawled.

---

## 📜 License

MIT © 2026 [Babel Agency Software](https://babel.com.tr) — Free for personal and commercial use.

---

## 🏢 Hakkında / About

Bu araç, Türkiye'nin önde gelen dijital ajanslarından biri olan **[Babel Agency](https://babel.com.tr)** tarafından geliştirilmiştir.  
Babel Agency; SEO, web geliştirme, dijital pazarlama ve yazılım çözümleri konularında kurumsal markalara hizmet vermektedir.

This tool is developed and open-sourced by **[Babel Agency](https://babel.com.tr)**, a leading Turkish digital agency specializing in SEO, web development, and digital marketing.

> 💡 **İpucu / Tip:** Bu araç, `babel.com.tr` gibi kurumsal web sitelerinin sitemap dosyalarını hızlıca oluşturmak için tasarlanmıştır. Hreflang, canonical URL takibi ve robots.txt denetimi ile tam SEO uyumlu XML sitemap üretir.

**İlgili Hizmetler / Related Services:**
- 🔍 [SEO Danışmanlığı](https://babel.com.tr) — Arama motoru optimizasyonu
- 🌐 [Web Geliştirme](https://babel.com.tr) — Kurumsal web sitesi tasarımı
- 📊 [Dijital Pazarlama](https://babel.com.tr) — Google Ads, sosyal medya yönetimi

---

<div align="center">

Made with ❤️ by [Babel Agency](https://babel.com.tr) · Runs entirely in your browser · Google-compatible XML sitemaps

[![babel.com.tr](https://img.shields.io/badge/🌐%20babel.com.tr-6366f1?style=for-the-badge)](https://babel.com.tr)
[![GitHub](https://img.shields.io/badge/GitHub-Babel--Agency--Software-181717?style=for-the-badge&logo=github)](https://github.com/Babel-Agency-Software)

</div>
