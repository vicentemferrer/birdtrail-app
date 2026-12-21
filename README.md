# Birdtrail App

Mobile geospatial application built with React Native and Expo for exploring and visualizing bird sightings across Chiloé Island in southern Chile.

🎥 **Demo Video:** [Watch on YouTube](https://youtu.be/ZfIj-hty5oQ)

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Available Scripts](#available-scripts)
- [License & Author](#license--author)

---

## Overview

**Birdtrail App** displays georeferenced bird observation markers on an interactive map, complete with custom avian icons, interactive callouts (species, date, observer, and observation details), marker clustering to prevent visual clutter, species filters, and subregion switching across Chiloé Island. Observation data is fetched dynamically from the eBird API when configured, with automatic fallback to bundled sample data for offline/local testing.

---

## Key Features

- **Interactive Geospatial Map:** Powered by `react-native-maps` (Google Maps SDK) with custom markers (`CustomMarker.tsx`) and a custom cross-platform callout system (`Callout.tsx`, `CalloutProvider.tsx`).
- **Marker Clustering:** Groups nearby sightings dynamically via `lib/clustering.ts`, `useClustering.ts`, `ClusterMarker.tsx`, and `ClusterModal.tsx` to keep map rendering responsive.
- **Chiloé Subregion Selector:** Switch datasets across 10 Chiloé communes (`Ancud`, `Castro`, `Chonchi`, `Curaco de Vélez`, `Dalcahue`, `Puqueldón`, `Queilén`, `Quellón`, `Quemchi`, `Quinchao`) mapped to eBird subregion codes (`CL-LL-*`).
- **Species Filtering:** Filter visible sightings by species via `Filters.tsx` and `FiltersProvider.tsx`.
- **Dynamic API with Local Fallback:** Reads `EXPO_PUBLIC_API_ENDPOINT` and `EXPO_PUBLIC_API_KEY` (`x-ebirdapitoken`) in `hooks/useBirds.ts`, falling back to `data/apiData.sample.json` when environment variables are omitted.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Expo (`~53.0.17`), React Native (`0.79.5`), React (`19.0.0`) |
| **Language** | TypeScript (`~5.8.3`) |
| **Navigation** | Expo Router (`~5.1.3`) |
| **Mapping & Visualization** | `react-native-maps` (`1.20.1`), `react-native-webview` (`13.13.5`) |
| **State Management** | React Context API & Custom Hooks |
| **UI & Assets** | `@expo/vector-icons`, `expo-font`, `expo-image`, `expo-splash-screen` |

---

## Project Structure

```text
birdtrail-app/
├── app/
│   ├── _layout.tsx                 # Root layout & navigation setup
│   └── index.tsx                   # Main map screen
├── components/
│   ├── core/                       # Core UI primitives
│   ├── Button.tsx
│   ├── Callout.tsx                 # Custom sighting callout card
│   ├── ClusterMarker.tsx           # Clustered marker badge
│   ├── ClusterModal.tsx            # Modal listing observations in a cluster
│   ├── ClusterModalContainer.tsx
│   ├── CustomMarker.tsx
│   ├── Filters.tsx                 # Species filter controls
│   ├── Icon.tsx
│   ├── Map.tsx                     # Map wrapper & marker orchestration
│   └── SubregionSelector.tsx       # Chiloé commune selector
├── contexts/
│   ├── CalloutProvider.tsx
│   ├── FiltersProvider.tsx
│   └── context.ts
├── data/
│   ├── apiData.sample.json         # Sample sighting dataset fallback
│   └── birds.json                  # Local species metadata
├── hooks/
│   ├── useBirds.ts                 # eBird API fetch & local fallback
│   ├── useClustering.ts
│   ├── useFilters.ts
│   ├── useMarkerData.ts
│   └── useModal.ts
├── lib/
│   ├── clustering.ts               # Spatial marker clustering logic
│   ├── constants.ts                # Theme colors & Chiloé subregion codes
│   ├── helpers.ts
│   └── types.ts
├── assets/                         # Fonts, icons, and images
├── app.json                        # Expo & Maps SDK configuration
└── package.json
```

---

## Prerequisites

- **Node.js** and **npm**
- **Expo Go** on a physical device, or **Android Studio** (Android Emulator) / **Xcode** (iOS Simulator)
- *(Optional)* An **eBird API key** for live regional bird observation data

---

## Installation & Setup

1. **Clone the repository and install dependencies:**
   ```bash
   git clone https://github.com/vicentemferrer/birdtrail-app.git
   cd birdtrail-app
   npm install
   ```

2. **Configure environment variables (optional):**
   Create a `.env` file if you want live eBird API observations instead of the bundled sample dataset:
   ```env
   EXPO_PUBLIC_API_ENDPOINT=https://api.ebird.org/v2/data/obs/{SUBREGION}/recent
   EXPO_PUBLIC_API_KEY=your_ebird_api_key
   ```

3. **Start the development server:**
   ```bash
   npx expo start
   ```

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm start` | Starts the Expo development server |
| `npm run android` | Launches the app on an Android emulator or device |
| `npm run ios` | Launches the app on an iOS simulator or device |
| `npm run web` | Launches the web build via Expo |
| `npm run lint` | Runs `expo lint` |

---

## License & Author

Developed by **Vicente Ferrer** ([@vicentemferrer](https://github.com/vicentemferrer)).
