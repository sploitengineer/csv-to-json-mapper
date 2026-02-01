# 🔄 CSV/Excel to JSON Mapper

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License">
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome">
  <img src="https://img.shields.io/badge/Vercel-Ready-black?logo=vercel" alt="Vercel Ready">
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

### Option 1: Use Hosted Version
Visit the live site: **[your-app.vercel.app](https://your-app.vercel.app)** *(update after deployment)*

### Option 2: Run Locally
Simply open `index.html` in your browser — no server needed!

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/csv-to-json-mapper.git

# Open in browser
start index.html   # Windows
open index.html    # macOS
xdg-open index.html # Linux
```

### Option 3: Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/csv-to-json-mapper)

Or manually:
1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Import your repository
4. Deploy (no configuration needed!)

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

## 📦 GitHub Details

**Recommended Repo Name:** `csv-to-json-mapper`

**Suggested Description:**
> 🔄 A free, privacy-first web tool to convert CSV and Excel files to JSON. Map columns, preview your data, and download — all in your browser. No uploads required.

**Topics/Tags:**
`csv` `json` `converter` `excel` `xlsx` `data-conversion` `privacy` `frontend` `javascript` `vercel`

---

## 📄 License

MIT License — feel free to use, modify, and distribute!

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
