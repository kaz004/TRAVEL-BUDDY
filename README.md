# TravelBuddy

Plan a trip day by day on a map, with an assistant that suggests places and puts them in order.

<div align="center">

  [![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
  [![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
  
</div>

---

## Screenshot

<div align="center">
  <img
    src="https://github.com/user-attachments/assets/3ff4656c-d7c0-49f1-94bf-10c51a5ae374"
    alt="TravelBuddy Homepage"
    width="800"
  />
</div>


---

## Features

- **Map** with street and satellite styles, and map tiles you can save for offline use
- **Itinerary** split by day, with places suggested and ordered by Gemini
- **Trip budget** with a running overview
- **Travel assistant** you can type to or talk to
- **Journal** entries for the places you visit
- **Music** previews matched to the destination, from Apple's public search

---

## Built with

- **React 18 + TypeScript** with [Vite](https://vite.dev/)
- **Zustand** for state, **Leaflet** for maps, **lucide-react** for icons
- **Google Gemini** (`@google/genai`) for place search, itinerary ordering, chat and speech
- Browser storage for journals, budgets and offline map tiles

---

## Run it

You need Node.js 20.19+ and a free [Gemini API key](https://aistudio.google.com/apikey).

```bash
npm install
cp .env.example .env.local   # Windows: copy .env.example .env.local
# put your key in GEMINI_API_KEY
npm run dev                  # http://localhost:5173
npm run typecheck            # check types
npm run build                # production build in dist/
```

Everything runs in the browser and talks to Gemini directly, so the key ships with the build:
use a key restricted to this project, and never a billed production key.

