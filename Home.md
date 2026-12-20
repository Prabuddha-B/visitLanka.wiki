# VisitLanka Documentation 🇱🇰

### *An island, a thousand stories.*

Welcome to the official documentation for **VisitLanka 2.0**, an interactive travel discovery and itinerary planning platform built around Sri Lanka's landscapes, culture and heritage.

[Live Application](https://prabuddha-b.github.io/visitLanka/) · [Source Code](https://github.com/Prabuddha-B/visitLanka) · [Latest Release](https://github.com/Prabuddha-B/visitLanka/releases/latest)

---

![VisitLanka Homepage](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/hero.webp)

## About VisitLanka

VisitLanka combines cinematic storytelling with practical travel planning tools. Users can explore destinations, save favourite places, organize multi-day itineraries, view weather forecasts and generate personalized travel journals.

The application operates entirely in the browser without requiring registration or a dedicated backend.

## Documentation Guide

| Documentation | Description |
|---|---|
| [[Getting Started]] | Installation, configuration and local development |
| [[User Guide]] | Discover destinations and navigate the application |
| [[Travel Studio]] | Create, organize and manage itineraries |
| [[Technical Architecture]] | Application structure and engineering decisions |
| [[API Integration]] | Weather services and interactive mapping |
| [[Testing and Quality Assurance]] | Automated testing and validation |
| [[Deployment]] | GitHub Actions and production hosting |
| [[Frequently Asked Questions]] | Common questions and troubleshooting |

---

## Core Features

### Cinematic Island Discovery

Experience Sri Lanka through four scroll-driven destination scenes.

- **Sigiriya** — Ancient heritage and panoramic landscapes.
- **Ella** — Mountain scenery and tea plantations.
- **Mirissa** — Tropical beaches and coastal experiences.
- **Yala** — Wildlife and natural landscapes.

### Advanced Destination Explorer

![Destination Search](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/search.webp)

Discover destinations through intelligent search and filtering.

- Photographic autocomplete suggestions
- Category and geographical filters
- Grid and list layouts
- Alphabetical and recommended sorting
- Shareable search URLs
- Persistent favourite destinations

### Interactive Travel Studio

![Travel Studio](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/studio-dark.webp)

Create and organize personalized travel itineraries through an interactive workspace.

- Multi-day trip planning
- Drag-and-drop destination scheduling
- Arrival times and visit durations
- Personal travel notes
- Interactive map synchronization
- Date-specific weather forecasts

[Open Travel Studio](https://prabuddha-b.github.io/visitLanka/planner.html)

### Weather Intelligence

VisitLanka integrates with Open-Meteo to provide destination-specific weather information.

- Current weather conditions
- Five-day forecasts
- Temperature and humidity
- Wind speed
- Precipitation probability
- Date-matched itinerary forecasts

Weather information is subject to external service availability and forecast coverage.

### Travel Journal

Transform a planned itinerary into a personalized travel document.

| Journal Preview | Additional Destinations |
|---|---|
| ![Page 1](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/journal-page-1.webp) | ![Page 2](https://raw.githubusercontent.com/Prabuddha-B/visitLanka/v2.0.0/docs/screenshots/journal-page-2.webp) |

Supported functionality includes:

- Printable A4 itineraries
- Browser-based PDF export
- Destination photography
- Personalized travel notes
- Google Maps destination links
- JSON backup and restoration

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, JavaScript, TypeScript |
| State Management | Redux Toolkit, React Redux |
| Styling | Tailwind CSS, CSS |
| Animation | GSAP, ScrollTrigger, Lenis |
| Mapping | Leaflet, OpenStreetMap |
| Weather | Open-Meteo API |
| Storage | Web Storage API |
| Build Tool | Vite |
| Testing | Vitest, Chrome DevTools Protocol |
| Deployment | GitHub Actions, GitHub Pages |

## Project Quality

| Metric | Version 2.0 |
|---|---|
| Automated tests | 31 passed |
| Test suites | 4 |
| Responsive viewport widths tested | 6 |
| Supported themes | Light and dark |
| TypeScript validation | Passed |
| Production build | Passed |
| Initial planner bundle reduction | 31.4% during optimization |

## Data and Privacy

VisitLanka stores travel plans and saved destinations locally within the user's browser.

- No user registration is required.
- Travel plans are stored on the current browser and device.
- Clearing browser storage may remove saved information.
- JSON export enables manual backup and transfer.
- Weather and map services require external network requests.

Users are encouraged to export important itineraries before clearing browser data.

## Known Limitations

- Automatic cross-device synchronization is unavailable.
- Destination discovery uses a curated catalogue.
- Weather forecasts are limited to supported forecast dates.
- Map connections represent itinerary order rather than road navigation.
- The contact interface does not include a dedicated messaging backend.

---

## Version History

| Version | Release | Description |
|---|---|---|
| [v2.0.0](https://github.com/Prabuddha-B/visitLanka/releases/tag/v2.0.0) | Travel Studio & Destination Discovery | Interactive planning, weather, maps and travel journals |
| [v1.0.0](https://github.com/Prabuddha-B/visitLanka/releases/tag/v1.0.0) | Island Atlas | Original cinematic travel recommendation experience |

[View Full Changelog](https://github.com/Prabuddha-B/visitLanka/blob/main/CHANGELOG.md)

## Project Background

VisitLanka originated as the final project for IBM's JavaScript Programming Essentials course on Coursera.

The project subsequently evolved into an independent frontend engineering initiative exploring modern React architecture, TypeScript, state management, asynchronous programming, interactive mapping and continuous deployment.

## Resources

- [Live Website](https://prabuddha-b.github.io/visitLanka/)
- [GitHub Repository](https://github.com/Prabuddha-B/visitLanka)
- [Technical Architecture](https://github.com/Prabuddha-B/visitLanka/blob/main/docs/architecture.md)
- [Release History](https://github.com/Prabuddha-B/visitLanka/releases)
- [Report an Issue](https://github.com/Prabuddha-B/visitLanka/issues)

---

## Author

**Prabuddha Bandara**

Computer Science Honours Undergraduate  
University of Peradeniya, Sri Lanka

[GitHub](https://github.com/Prabuddha-B) · [LinkedIn](https://www.linkedin.com/in/prabuddhabandara/)

---

*Designed and developed in Sri Lanka 🇱🇰*
