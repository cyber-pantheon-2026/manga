# 📖 Cyber Pantheon Manga — Official Webcomic Asset CDN & Manifest

> Official manga & one-shot webcomic static asset repository and chapter manifest (`chapters.json`) for **Cyber Pantheon**, consumed directly by the [Cyber Pantheon Homepage](https://cyber-pantheon-2026.github.io/homepage/).
>
> 🌐 **Live Manifest URL**: `https://cyber-pantheon-2026.github.io/manga/chapters.json`

---

## 🗂️ Repository Layout

```text
manga/
├── .nojekyll
├── chapters.json                                   # Master manifest read by homepage Manga tab
├── chapters/
│   └── 000001.claude-deepseek-sleepover/
│       ├── cover.webp                              # 960×720 4:3 card cover thumbnail
│       ├── page01_zh-TW.webp                       # 1800×3120 Traditional Chinese edition
│       ├── page01_en.webp                          # 1800×3120 English edition
│       ├── page01_ja.webp                          # 1800×3120 Japanese edition
│       └── page01_textless.webp                    # 1800×3120 Textless archive edition
└── README.md
```

---

## 📚 Adding Future Chapters (`000002.*`, `000003.*`, ...)

1. Produce high-resolution PNG masters inside the private `manager` repo under:
   `projects/manga/<NNNNNN>.<slug>/output/pageXX_{zh-TW,en,ja,textless}.png`
2. Convert pages to web-optimized **WebP** (`q=90`, max width `1800px` for crisp speech bubbles) + a `960×720` `cover.webp` into:
   `website/manga/chapters/<NNNNNN>.<slug>/`
3. Append the new chapter entry to root `chapters.json` (preserving `id`, `slug`, tri-lingual `title`/`subtitle`/`description`, `cover`, `pages.{zh-TW,en,ja}`, `pageCount`, `characters`, `tags`, `publishedAt`, `links`) and bump `updatedAt`.
4. Commit & push to `main` — GitHub Pages updates `https://cyber-pantheon-2026.github.io/manga/chapters.json` automatically!

---

## 📜 License
© Cyber Pantheon Production Committee (`cyber-pantheon-2026`). All original artwork and characters reserved.
