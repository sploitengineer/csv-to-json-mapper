# 🔄 CSV/Excel to JSON Mapper

<p align="center">
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome">
  <img src="https://img.shields.io/badge/Vercel-black?logo=vercel" alt="Vercel">
</p>

<p align="center">
  <strong>A free, privacy-first web tool to convert CSV and Excel files to JSON.</strong><br>
  Map columns, preview your data, and download — all in your browser. No uploads required.
</p>

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔒 **Privacy-First** | Data stays in your browser — never uploaded to any server |
| 📁 **Multiple Formats** | Supports CSV, XLSX, and XLS files |
| 🎯 **Flexible Mapping** | Choose primary key and multiple value columns |
| 👁️ **Live Preview** | See exactly what you'll get before exporting |
| ⬇️ **Instant Download** | One-click JSON file download |
| 🎨 **Drag & Drop** | Easy file upload with drag and drop |
| 📱 **Responsive** | Works on desktop, tablet, and mobile |

---

## 🚀 Quick Start

Visit the live site: **[csv-to-json-mapper.vercel.app](https://csv-to-json-mapper.vercel.app/)**
---

## 📖 Usage

1. **Upload a File** — Click or drag & drop a CSV/Excel file
2. **Select Primary Column** — Choose the column for JSON keys (e.g., "id", "domain")
3. **Select Secondary Columns** — Choose value columns to map
4. **Preview** — Check the first 10 items before downloading
5. **Download** — Get your complete JSON file

### Example

**Input CSV:**
| domain | name | category |
|--------|------|----------|
| google.com | Google | Search |
| github.com | GitHub | Development |

**Output JSON (Primary: domain, Secondary: name):**
```json
{
  "google.com": "Google",
  "github.com": "GitHub"
}
```

**Output JSON (Primary: domain, Secondary: name + category):**
```json
{
  "google.com": {
    "name": "Google",
    "category": "Search"
  },
  "github.com": {
    "name": "GitHub",
    "category": "Development"
  }
}
```

---

## 🎯 Use Cases

- **Create lookup tables** for configuration files
- **Transform spreadsheets** to JSON for APIs
- **Generate mock data** for development
- **Convert exports** from databases/CRMs to JSON format
- **Build i18n translation** files from spreadsheets

---

## 🛠️ Tech Stack

- **HTML5 / CSS3 / JavaScript** — Pure frontend, no build tools needed
- **[PapaParse](https://www.papaparse.com/)** — Fast CSV parsing
- **[SheetJS](https://sheetjs.com/)** — Excel file support
- **[Font Awesome](https://fontawesome.com/)** — Beautiful icons

---

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Open an issue for bugs or feature requests
- Submit a pull request with improvements
- Star the repo if you find it useful ⭐

---

<p align="center">
  Made with ❤️ for developers who value privacy
</p>
