# 🌍 TravelBuddy

<div align="center">
  
  ### Your AI-powered guide to the world.
  **Discover, Plan, and Explore.**
  
  [![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
  [![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB)](https://reactnative.dev/)
  [![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
  
  [Documentation](#documentation) | [Report Bug](#issues) | [Request Feature](#contributing)
</div>

---

## 📸 Screenshot

<div align="center">
  <img
    src="https://github.com/user-attachments/assets/3ff4656c-d7c0-49f1-94bf-10c51a5ae374"
    alt="TravelBuddy Homepage"
    width="800"
  />
</div>


---

## ✨ Features

### 🗺️ **Interactive Maps**
- **3D Satellite Views** - Explore destinations in stunning 3D perspective
- **Street View Integration** - Virtual tours of your travel locations
- **Hybrid & Terrain Maps** - Multiple map types for better navigation
- **Offline Maps** - Download maps for offline access in remote areas

### 💰 **Team Budget Management**
- **Shared Budgets** - Create and manage trip budgets with your team
- **Expense Tracking** - Track every penny spent during your journey
- **Smart Split Calculations** - Automatic bill splitting among team members
- **Settlement Tracking** - Know exactly who owes whom
- **Real-time Sync** - Budget updates sync instantly across all devices

### 🤖 **AI Travel Assistant**
- **Natural Conversations** - Chat with AI using casual language and slangs
- **Voice Responses** - Text-to-speech with customizable personalities
- **Smart Recommendations** - Get personalized travel suggestions
- **Multi-language Support** - Communicate in your preferred language
- **Context-aware** - AI remembers your conversation history

### 🎵 **Music & Entertainment**
- **Curated Playlists** - Music recommendations based on your destination
- **Offline Downloads** - Download songs for offline listening
- **Spotify Integration** - Sync your favorite playlists
- **Location-based Music** - Discover local music from your travel destinations
- **Background Playback** - Music plays while exploring other features

### 📍 **Smart Itinerary**
- **AI-powered Planning** - Generate complete itineraries instantly
- **Day-by-day Breakdown** - Organized schedule for your entire trip
- **Place Recommendations** - Hotels, restaurants, attractions, and more
- **Cost Estimates** - Budget breakdown for each activity
- **Customizable Plans** - Edit and adjust itineraries to your preferences

---

## 🚀 Tech Stack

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

