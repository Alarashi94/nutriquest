

# 🛡️ NutriQuest

### Track your food. Build your habits. Level up.

![Version](https://img.shields.io/badge/Version-0.2.0-blue)
![Status](https://img.shields.io/badge/Status-Active_Development-brightgreen)
![Platform](https://img.shields.io/badge/Platform-PWA-purple)
![Hosting](https://img.shields.io/badge/Hosting-GitHub_Pages-black)
![Storage](https://img.shields.io/badge/Storage-IndexedDB-orange)

---

## 🚀 Launch NutriQuest

[**Open NutriQuest**](https://alarashi94.github.io/nutriquest/)

A personal nutrition tracking application designed for mobile, desktop and everyday use.

Install it on your phone and use it like a native application. No app store, subscription or user account required.


## 🎯 About the Project

NutriQuest is a personal, mobile-first nutrition tracking application designed to support sustainable fat loss while helping preserve muscle mass.

Originally developed from a personalized Excel nutrition tracker, the project has evolved into a Progressive Web App (PWA) combining nutrition tracking, personalized food management, weight progress and RPG-inspired gamification.

The application focuses on making everyday food tracking simple, accurate and enjoyable.

**The philosophy:**

- Photograph once.
- Save once.
- Log with one tap.
- Calculate automatically.
- Make progress enjoyable.

NutriQuest is developed exclusively for personal use.

## ✨ Features

### 🥗 Daily Nutrition Tracking

- Daily calorie and macronutrient tracking.
- Separate workout-day and rest-day nutrition profiles.
- Personalized daily nutrition targets.
- Energy and macronutrient progress visualization.
- Sugar tracking and nutritional indicators.
- Daily food diary.
- Historical nutrition records.
- Quick food logging.
- Copy meals from previous days.

### 🍎 Personal Food Library

Build your own collection of supermarket products from Lidl, Netto, Aldi, REWE, EDEKA and other retailers.

- Create and edit food products.
- Product photographs and nutrition label images.
- Barcode identification.
- Open Food Facts integration.
- Brand and retailer information.
- Product categories and suggestions.
- Nutritional information and package sizes.
- Duplicate product detection and merging.
- Archive and restore products.
- Permanently delete products.
- Plausibility checks for nutritional values.

### ⚖️ Intelligent Portion Management

NutriQuest supports different ways of measuring and consuming food.

- Gram-based quantities.
- Millilitre-based quantities.
- Custom product portions.
- Default portions.
- One-tap portion logging.
- Half, single and double portions.
- Full-package calculations.
- Ready meals and saved meal combinations.
- Homemade recipes.

Nutritional values are calculated automatically based on the selected quantity and the product's nutritional reference.

### 📸 Product Photography

Keep visual records of your personal food collection.

- Front packaging photographs.
- Nutrition label photographs.
- Automatic image resizing and compression.
- Optimized thumbnails.
- Full-screen image viewer.
- Pinch-to-zoom support.
- Locally stored product photographs.

### 📷 Barcode Scanning

Scan product barcodes using your device camera.

- Browser-based barcode detection.
- Open Food Facts product lookup.
- Automatic product information retrieval where available.
- Suggested food categories.
- Duplicate detection.
- Product information review before saving.

### 📊 Weight and Progress Tracking

- Personal weight history.
- Progress charts.
- Nutrition history.
- Workout-day and rest-day target snapshots.
- Personal journey overview.

### 🎮 Gamification and Achievements

Make consistency enjoyable through RPG-inspired progression.

- Experience points (XP).
- Player levels and progression.
- Achievement collections.
- Daily tracking streaks.
- Personal milestones.
- Motivational rewards.
- Unlockable cosmetic rewards.

Achievements reward consistency and sustainable habits, never eating less or restrictive behaviour.

### 🎨 User Experience

- Modern mobile-first interface.
- Dark and light themes.
- Responsive desktop and mobile layouts.
- Offline functionality.
- Improved Android back navigation.
- Streamlined food-adding workflow.
- Local data storage.
- Backup and restore.
- Backup reminders.

## 🧠 Development Status

### Version 0.1 — Foundation

- [x] Mobile-first application
- [x] Daily nutrition tracking
- [x] Personal food database
- [x] Excel workbook import
- [x] Product photography
- [x] Barcode scanning
- [x] Weight history
- [x] Basic gamification
- [x] PWA support
- [x] GitHub Pages deployment
- [x] Backup and restore

### Version 0.2 — Food Experience

- [x] Improved mobile navigation
- [x] Streamlined food-adding workflow
- [x] Product deletion and archiving
- [x] Product photo viewer and zoom
- [x] Automatic image optimization
- [x] Improved portion management
- [x] Category suggestions
- [x] Barcode lookup improvements
- [x] Duplicate detection and merging
- [x] Improved backup experience

### Future Development

NutriQuest remains under active development. Future improvements will be determined through personal use, testing and identified needs.

No features or release dates are committed for future versions.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | Preact |
| Build system | Vite |
| Local database | IndexedDB |
| Database library | idb |
| Application | Progressive Web App |
| Offline support | Service Worker / Workbox |
| Excel import | read-excel-file |
| Barcode detection | Browser BarcodeDetector |
| Product database | Open Food Facts API |
| Hosting | GitHub Pages |
| Testing | Vitest |

## 📱 Installation

### Android

1. Open NutriQuest using Google Chrome.
2. Visit [NutriQuest](https://alarashi94.github.io/nutriquest/).
3. Open the browser menu.
4. Select **Add to Home screen** or **Install app**.
5. Confirm the installation.

### iOS

1. Open NutriQuest using Safari.
2. Tap the Share button.
3. Select **Add to Home Screen**.

### Desktop

Open the application through your browser. The development version can also be started locally using Vite.

## 🔒 Privacy and Data Ownership

NutriQuest is designed around local-first data storage.

- No user account is required.
- No central database is currently used.
- Food products, diary entries, weight records and photographs are stored locally using IndexedDB.
- No automatic cross-device synchronization.
- Personal data is not uploaded to GitHub.
- Backups can be exported and restored manually.
- External product lookups use Open Food Facts.

**Important:** Clearing browser site data or uninstalling the application can remove locally stored information. Regular backups are strongly recommended.

## 💾 Backup and Recovery

NutriQuest includes a backup and restore mechanism.

Users can export their application data and restore it when needed.

Regular backups are particularly important before browser resets, device changes or major application updates.

## 📦 Repository Structure

The project separates its development source from its production deployment.

- **Source code:** Application components, database logic, calculations, tests and build configuration.
- **Production build:** Compiled files published through GitHub Pages.
- **PC test package:** A local Windows testing package.

The production website is deployed from the repository root.

## 👨‍💻 Development

Clone the development source and install dependencies:

```bash
npm install
```

Start the local development server:

```bash
npm run dev
```

Run the test suite:

```bash
npm test
```

Build the production application:

```bash
npm run build
```

The production files are generated in the `dist/` directory.

## ⚠️ Disclaimer

NutriQuest is a personal nutrition tracking tool and does not provide medical advice.

Nutritional calculations and weight trends are estimates. Individual results may vary.

The application is intended to support informed personal nutrition tracking and sustainable habits.

---

## 🛡️ Project Identity

**NUTRIQUEST**

*Your personal nutrition adventure.*

**Track your food. Build your habits. Level up.**

Developed as an independent personal software project.

**Version 0.2.0 — Active Development**
