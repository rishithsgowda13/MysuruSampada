<div align="center">

<img src="./public/mysuru-sampada-logo.jpg" alt="Mysuru Sampada Logo" width="160" />

# 🏛️ Mysuru Sampada

**Digital heritage & tourism showcase**

An interactive web application for exploring Mysuru's cultural landmarks, hidden gems, local cuisine, and traditional artisans—complete with multi-language support, theme switching, and a guided trip planner.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-mysurusampada.vercel.app-800000?style=for-the-badge&logo=vercel&logoColor=white)](https://mysurusampada.vercel.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![React Router](https://img.shields.io/badge/React%20Router-7-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Framer Motion](https://img.shields.io/badge/Framer%20Motion-12-0055FF?style=for-the-badge&logo=framer&logoColor=white)](https://www.framer.com/motion/)

</div>

---

## Problem & Solution

**The Problem:** Visitors and locals looking to explore Mysuru's royal heritage, lesser-known cultural spots, and traditional craft workshops often face scattered information, language barriers, and static travel guides.

**The Solution:** Mysuru Sampada brings curated heritage sites, artisan profiles, local food spots, and trip planning together into a single responsive web app with English, Hindi, and Kannada support, helping travelers discover both iconic landmarks and local crafts in one place.

---

## Key Features

- **Curated Heritage & Craft Discovery:** Browse famous places, hidden gems, hotels, local food, culture, and artisan workshops across `/explore`, `/explore/:type`, `/landing`, and `/artisan/:id` (powered by static datasets in `src/data/` plus user-submitted places saved in `localStorage`).
- **Multi-Language Support (i18n):** Instant switching between **English**, **Hindi (हिंदी)**, and **Kannada (ಕನ್ನಡ)** via `LanguageContext`, persisted in `localStorage`.
- **Light & Dark Themes:** Adaptive light and dark modes (`Layout.jsx`, `ThemeToggle.jsx`) with an HTML5 Canvas `ParticleBackground` rendered in dark mode.
- **Role-Based Dashboards (Simulated Auth):** Client-side login and role routing for **User**, **Partner**, and **Admin/Owner** dashboards (`UserDashboard`, `PartnerDashboard`, `OwnerDashboard`), guarded by `ProtectedRoute` and `MaintenanceGuard` using `localStorage` and demo credentials.
- **Trip Planning & Voyage Itinerary Builder:** Guided trip planner (`/trip-planning`) and multi-tab itinerary/expense workspace (`/voyage/*`) using a simulated `localStorage` entity store and mock itinerary generator (`src/api/base44Client.js`).
- **Map & Nearby Spots View:** `/map` (`MapView.jsx`) uses the browser Geolocation API to launch external Google Maps directions and displays static nearby artisan spots *(the embedded Google Maps iframe currently uses a placeholder key)*.
- **Community Place Submissions:** Floating action button on `/landing` opens `SubmissionModal` to submit new entries stored in `localStorage`.

---

## System Architecture

```mermaid
flowchart TD
    U["User Browser"] --> R["App.jsx (React Router + MaintenanceGuard)"]
    R --> A["AuthContext & LanguageContext (localStorage)"]
    R --> D["Role Dashboards (User / Partner / Owner)"]
    R --> E["Explore, PlacesList & ArtisanProfile"]
    R --> V["TripPlanning & Voyage App (/voyage/*)"]
    R --> M["MapView (/map)"]

    E --> SD["Static Data (placesData.js, artisans.js)"]
    E --> LS["localStorage (favorites, approved_places)"]
    V --> MC["Mock Client (base44Client.js -> localStorage)"]
    M --> GEO["Browser Geolocation & External Google Maps"]
```

---

## Project Structure

```text
Mysuru Sampada/
├── public/
│   ├── mysuru-sampada-logo.jpg     # Active app logo
│   └── vite.svg                    # Favicon referenced in index.html
├── screenshots/                    # UI screenshots for README
├── src/
│   ├── api/
│   │   ├── base44Client.js         # localStorage mock entity store & itinerary generator
│   │   └── supabaseClient.js       # Supabase client scaffold (not yet wired to UI)
│   ├── components/
│   │   ├── trip/                   # Itinerary, schedule, expenses, hotel/place cards
│   │   ├── ui/                     # Reusable Radix/shadcn-style UI primitives
│   │   ├── BroadcastBanner.jsx
│   │   ├── LanguageSwitcher.jsx
│   │   ├── Layout.jsx
│   │   ├── MaintenanceGuard.jsx
│   │   ├── Navbar.jsx
│   │   ├── ParticleBackground.jsx
│   │   ├── ProtectedRoute.jsx
│   │   ├── SubmissionModal.jsx
│   │   └── ThemeToggle.jsx
│   ├── context/
│   │   ├── AuthContext.jsx         # Client-side auth state (localStorage)
│   │   └── LanguageContext.jsx     # EN / HI / KN translations
│   ├── data/
│   │   ├── artisans.js             # Static artisan profiles & reviews
│   │   └── placesData.js           # Static places, food, culture, hotels
│   ├── pages/
│   │   ├── dashboards/             # UserDashboard, PartnerDashboard, OwnerDashboard
│   │   ├── trip-planner/           # TravelAIHome, TripDetail, TravelAILayout
│   │   ├── ArtisanProfile.jsx
│   │   ├── Explore.jsx
│   │   ├── Home.jsx
│   │   ├── Login.jsx / Signup.jsx / ForgotPassword.jsx
│   │   ├── Maintenance.jsx
│   │   ├── MapView.jsx
│   │   ├── PlacesList.jsx
│   │   ├── Settings.jsx
│   │   └── TripPlanning.jsx
│   ├── voyage-app/                 # Voyage trip creation & management views
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── tailwind.config.js
└── vite.config.js
```

---

## Getting Started (Local Setup)

### Prerequisites
- Node.js (v18+ recommended) and npm

### Installation & Running

```bash
# 1. Install dependencies
npm install

# 2. Start the development server
npm run dev
```

### Available Scripts (from `package.json`)

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the production bundle to `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the project |

### Environment Variables

The scaffolded `src/api/supabaseClient.js` reads the following Vite environment variables (create a local `.env` file if wiring up Supabase; never commit `.env` with real keys):

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

---

## Screenshots

| Light Mode | Dark Mode |
| :---: | :---: |
| ![Home Light](./screenshots/home-light.png) | ![Home Dark](./screenshots/home-dark.png) |

| Hindi (i18n) | Explore |
| :---: | :---: |
| ![Home Hindi](./screenshots/home-hindi.png) | ![Explore](./screenshots/explore.png) |

| Trip Creation | Admin Dashboard |
| :---: | :---: |
| ![Create Trip](./screenshots/create-trip.png) | ![Admin Dashboard](./screenshots/admin-dashboard.png) |
