# 🗄️ MicroSD Setup & Article Library

The ESP32 CYD Survival Wiki reads all articles, field manuals, and search databases dynamically from a standard FAT32 microSD card.

---

### 📁 Directory Layout
```text
/
├── config.txt              # System runtime settings (SSID, AP channel, IP)
├── data/
│   └── search.json.gz      # Gzipped keyword lookup index
├── library/
│   ├── field-guide/        # 10 compiled quick-reference emergency guides
│   │   ├── 0001.txt
│   │   └── ...
│   └── fm21-76/            # US Army FM 21-76 (62 structured chapters)
│       ├── 0001.txt
│       └── ...
└── wiki/
    └── articles/           # 61 Markdown-formatted emergency guides
        ├── first-aid-*.md
        ├── water-*.md
        ├── shelter-*.md
        └── fire-*.md
```

---

### ✍️ Adding Custom Articles
You can add your own Markdown articles to `/wiki/articles/`:
1. Use standard Markdown headers (`#`, `##`, `###`), bullet points, and tables.
2. Include frontmatter metadata at the top:
   ```markdown
   ---
   title: Emergency Radio Frequencies
   category: communications
   tags: radio, ham, frs, gmrs, noaa
   ---
   ```
3. Keep file encoding as standard **UTF-8** with Unix line breaks (`LF`).
