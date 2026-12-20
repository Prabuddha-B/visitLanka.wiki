<div align="center">

# VisitLanka 🇱🇰

### *An island, a thousand stories.*

**Travel Discovery · Interactive Planning · Cinematic Storytelling**

[![Live Website](https://img.shields.io/badge/Live_Website-VisitLanka-0D9488?style=for-the-badge&logo=githubpages&logoColor=white)](https://prabuddha-b.github.io/visitLanka/)
[![Version](https://img.shields.io/badge/Version-2.0.0-172B3A?style=for-the-badge)](https://github.com/Prabuddha-B/visitLanka/releases/tag/v2.0.0)
[![Source Code](https://img.shields.io/badge/Source_Code-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/Prabuddha-B/visitLanka)

![VisitLanka](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/hero.webp)

</div>

## 🌏 Overview

VisitLanka is an interactive travel discovery and itinerary planning platform that brings Sri Lanka's landscapes, culture and heritage to life through cinematic storytelling and modern frontend technologies.

Explore destinations, save favourite places, organize personalized journeys and generate travel journals directly from your browser.

No registration or dedicated backend is required.

---

## 🧭 Explore the Experience

| Feature | Description |
|---|---|
| 🎬 **Island Atlas** | Experience Sigiriya, Ella, Mirissa and Yala through cinematic scrolling. |
| 🔍 **Destination Explorer** | Discover places using autocomplete, filters and shareable searches. |
| ❤️ **Saved Places** | Build a personal collection of favourite destinations. |
| 🗺️ **Travel Studio** | Create multi-day itineraries with interactive maps and scheduling. |
| 🌦️ **Weather Intelligence** | View current conditions and destination-specific forecasts. |
| 📖 **Travel Journal** | Generate printable itineraries and portable trip backups. |
| 🌓 **Adaptive Interface** | Switch between light and dark themes across responsive layouts. |

---

## 🚀 Getting Started

### For travellers

1. Visit the [homepage](https://prabuddha-b.github.io/visitLanka/).
2. Scroll through the cinematic island journey.
3. Select **Explore** or search for a destination.
4. Open destination details to view travel tips and weather.
5. Save interesting destinations using the heart icon.
6. Select **Plan trip** to create your itinerary.
7. Organize your journey and export your travel journal.

### Search shortcuts

| Action | Shortcut |
|---|---|
| Open search | `Ctrl + K` / `Cmd + K` |
| Navigate suggestions | `↑` / `↓` |
| Select destination | `Enter` |
| Close search | `Esc` |

![Destination Search](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/search.webp)

---

## 🗺️ Travel Studio

Travel Studio is the central workspace for organizing personalized journeys.

![Travel Studio](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/studio-dark.webp)

### Planning your journey

- Create a trip with a name, start date and duration.
- Add destinations from your saved collection.
- Organize destinations across multiple days.
- Reorder stops using drag-and-drop or keyboard controls.
- Add arrival times, visit durations and personal notes.
- Visualize your itinerary using synchronized map markers.
- Check weather forecasts for supported travel dates.

**[Open Travel Studio →](https://prabuddha-b.github.io/visitLanka/planner.html)**

> Map connections illustrate the planned destination sequence.
> They do not provide turn-by-turn navigation or road directions.

---

## 📖 Travel Journal & Export

Transform your itinerary into a personalized travel companion.

| Export format | Purpose |
|---|---|
| **PDF** | Save a formatted itinerary through the browser print dialog. |
| **Print** | Generate a physical A4 travel journal. |
| **JSON** | Back up and transfer trip information between devices. |

### Journal preview

| Page 01 | Page 02 |
|:---:|:---:|
| ![Journal 1](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/journal-page-1.webp) | ![Journal 2](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/journal-page-2.webp) |

JSON imports are validated before users confirm replacement of an existing itinerary.

---

## 🎨 Design Experience

VisitLanka combines editorial typography, immersive photography, scroll-driven animations and a visual identity inspired by Sri Lanka's natural landscapes.

| Midnight Theme | Daylight Theme |
|:---:|:---:|
| ![Dark](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/categories-dark.webp) | ![Light](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/categories-light.webp) |

The interface supports responsive layouts, keyboard navigation, focus management and reduced-motion preferences.

### Island Journal

An interactive photography gallery celebrating Sri Lankan culture, everyday life and natural beauty.

![Island Journal](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/about.webp)

---

## 🛠️ Technical Overview

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, JavaScript |
| State Management | Redux Toolkit, React Redux |
| Styling | Tailwind CSS 4, CSS |
| Animation | GSAP, ScrollTrigger, Lenis |
| Mapping | Leaflet, OpenStreetMap |
| Weather | Open-Meteo REST API |
| Persistence | Web Storage API |
| Testing | Vitest, Chrome DevTools Protocol |
| Build | Vite 8, npm |
| Deployment | GitHub Actions, GitHub Pages |

### System Architecture

```mermaid
flowchart TD
    A[React Application] --> B[Destination Discovery]
    A --> C[Travel Studio]
    A --> D[Cinematic Experience]

    B --> E[Destination Catalogue]
    B --> F[Redux Toolkit]
    C --> F

    F <--> G[Local Storage]

    B --> H[Weather Service]
    C --> H
    H --> I[Open-Meteo API]

    C --> J[Leaflet and OpenStreetMap]
    C --> K[Travel Journal]
    K --> L[PDF and JSON Export]

    D --> M[GSAP and Lenis]
```

[View Detailed Technical Architecture →](https://github.com/Prabuddha-B/visitLanka/blob/main/docs/architecture.md)

---

## 💻 Local Development

### Prerequisites

- Node.js 24
- npm
- Git

### Installation

```bash
git clone https://github.com/Prabuddha-B/visitLanka.git
cd visitLanka
npm ci
npm run dev
```

Open `http://localhost:5173/visitLanka/` in your browser.

### Available commands

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run typecheck` | Validate TypeScript |
| `npm run test:run` | Execute automated tests |
| `npm run build` | Generate production build |
| `npm run preview` | Preview production build |

---

## 🧪 Testing & Quality Assurance

VisitLanka uses automated testing, browser regression checks and continuous integration to validate application behaviour.

| Engineering metric | v2.0.0 result |
|---|---|
| Automated tests | 31 passed |
| Test suites | 4 passed |
| Responsive viewport widths | 6 |
| Interface themes | 2 |
| TypeScript validation | Passed |
| Production build | Passed |
| Initial planner bundle reduction | 31.4% |

### Testing coverage

- Itinerary state management
- Destination filtering and search
- Weather data processing
- JSON import and export validation
- Responsive navigation
- Keyboard interactions and focus restoration

[View CI/CD Workflows →](https://github.com/Prabuddha-B/visitLanka/actions)

---

## ☁️ Deployment

VisitLanka is deployed as a static web application through GitHub Pages.

```mermaid
flowchart LR
    A[Feature Branch] --> B[Development]
    B --> C[Pull Request]
    C --> D[Automated Validation]
    D --> E[Main Branch]
    E --> F[GitHub Pages]
```

GitHub Actions performs dependency installation, TypeScript validation, automated testing and production builds before deployment.

**Production URL**

https://prabuddha-b.github.io/visitLanka/

---

## 🔒 Data & Privacy

- No user account is required.
- Saved destinations and itineraries remain in browser storage.
- Clearing browser storage may remove saved information.
- JSON export provides a portable backup mechanism.
- Weather forecasts and map tiles require external network requests.

Users are encouraged to export important itineraries before clearing browser data.

---

## ❓ Frequently Asked Questions

### Is VisitLanka free to use?

Yes. The application is publicly accessible without registration.

### Can I save my trip?

Yes. Your itinerary is saved locally in your browser and can be exported as JSON.

### Can I transfer my trip to another device?

Export your trip as a JSON file and import it on the destination device.

### Can I download my itinerary as a PDF?

Open Travel Studio, select Export, choose Print / Save as PDF and select your browser's PDF destination.

### Why is weather information unavailable?

Weather availability depends on network connectivity, external service availability and the supported forecast period.

### Does VisitLanka provide driving directions?

The interactive map visualizes itinerary order. Google Maps destination links are available through the travel journal.

### Does the application work on mobile?

Yes. VisitLanka includes responsive layouts, mobile navigation and touch-friendly planning controls.

---

## 📦 Release History

| Version | Release | Highlights |
|---|---|---|
| [v2.0.0](https://github.com/Prabuddha-B/visitLanka/releases/tag/v2.0.0) | Travel Studio & Destination Discovery | Interactive planning, weather, mapping, exports and TypeScript integration |
| [v1.0.0](https://github.com/Prabuddha-B/visitLanka/releases/tag/v1.0.0) | Island Atlas | Cinematic storytelling and destination recommendations |

[View Changelog](https://github.com/Prabuddha-B/visitLanka/blob/main/CHANGELOG.md) · [All Releases](https://github.com/Prabuddha-B/visitLanka/releases)

---

## 🎓 Project Background

VisitLanka originated as the final project for IBM's **JavaScript Programming Essentials** course on Coursera.

It subsequently evolved into an independent frontend engineering project exploring React, TypeScript, state management, asynchronous programming, interactive mapping, software testing and continuous deployment.

[View IBM Course Certificate](https://www.coursera.org/account/accomplishments/verify/R1PAMYFHTXZN)

## 🙏 Acknowledgements

- [Open-Meteo](https://open-meteo.com/) — Weather data
- [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) — Geographic data
- [Leaflet](https://leafletjs.com/) — Interactive mapping
- [GSAP](https://gsap.com/) — Animation framework
- [Lucide](https://lucide.dev/) — Interface icons
- [IBM](https://www.ibm.com/) and [Coursera](https://www.coursera.org/) — Original course foundation

---

<div align="center">

### Developed by Prabuddha Bandara

Computer Science Honours Undergraduate  
University of Peradeniya, Sri Lanka

[GitHub](https://github.com/Prabuddha-B) · [LinkedIn](https://www.linkedin.com/in/prabuddhabandara/) · [Report an Issue](https://github.com/Prabuddha-B/visitLanka/issues)

**Designed and developed in Sri Lanka 🇱🇰**

*An island, a thousand stories.*

</div>