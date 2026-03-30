# 📱 WhatsApp Marketing CRM

A browser-based CRM tool that helps you send personalized WhatsApp messages to leads imported from an Excel file — no backend, no installation, runs entirely in the browser.

---

## ✨ Features

- 📁 Import leads from `.xlsx` / `.xls` files
- 🤖 Auto-generates personalized messages based on business category
- 📱 One-click WhatsApp redirect with pre-filled message
- 🔍 Search & filter leads by category (restaurants, doctors, real estate, etc.)
- ✅ Track sent status (persisted in `localStorage`)
- 📊 Live stats: total, WhatsApp-ready, sent, remaining

---

## 🚀 Getting Started

1. Clone or download this repo
2. Open `index.html` in your browser
3. Upload your Excel file
4. Start sending!

> No server needed. Everything runs client-side.

---

## 📋 Excel File Format

Your `.xlsx` file should have these columns:

| Column | Description |
|---|---|
| `title` | Business / contact name |
| `phone` | Phone number (Moroccan format: `+212...`) |
| `city` | City |
| `categories/0` | Business category (restaurant, doctor, immobilier, etc.) |

---

## 🗂️ Business Categories

| Category | Keywords detected |
|---|---|
| 🍽️ Restaurant | `restaurant`, `cafe`, `coffee` |
| 👨‍⚕️ Doctor | `doctor`, `clinic`, `dent`, `médecin` |
| 🏠 Real Estate | `immobilier`, `real estate`, `agence` |
| 💼 Other | anything else |

---

## 🛠️ Tech Stack

- Vanilla HTML / CSS / JavaScript
- [SheetJS (xlsx)](https://sheetjs.com/) for Excel parsing
- WhatsApp `wa.me` deep links
- `localStorage` for state persistence

---

## 📁 Project Structure

```
├── index.html       # Main app (single file)
├── messages.txt     # Sample outreach message templates
└── README.md
```
