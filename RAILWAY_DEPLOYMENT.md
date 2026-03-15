# Railway.com Deployment Guide

## Setup für Railway.com

Railway.com ist die schnellere & simplere Alternative zu Render.com.

### Schritt 1: Anmelden & Projekt erstellen

1. [Railway.com](https://railway.app) öffnen → GitHub mit Rhiiiino Account verbinden
2. **New Project** → **Deploy from GitHub repo**
3. `Rhiiiino/PR-Puls-render` auswählen

### Schritt 2: Automatische Konfiguration

Railway erkennt automatisch:
- ✅ Node.js Projekt (wegen `package.json`)
- ✅ Build: `npm install`
- ✅ Start: `npm start`

**Das wars!** → Deploy startet automatisch

### Schritt 3: URL nutzen

Nach ~2 Min erhältst du:
- **Dashboard**: `https://pr-puls-render.up.railway.app/dashboard.html`
- **Input**: `https://pr-puls-render.up.railway.app/input.html`

(Subdomain ändert sich je nach Deployment)

## Besonderheiten Railway vs Render

| Feature | Railway | Render |
|---------|---------|--------|
| **Setup-Zeit** | 2-3 Min | 5-10 Min |
| **UI** | Modern & schnell | Etwas cluttered |
| **Free Tier** | $5/Monat Credits | 0,50 $/Monat |
| **Always-On** | Automatisch inklusive | Hibernates nach 15 Min |
| **Speed** | Sehr schnell | Gut |

## Lokales Testen (auch für Railway)

```bash
npm install
npm start
# → http://localhost:3000
```

## Wenn etwas schiefgeht

Railway hat gutes Logging:
1. Project Dashboard → **Deployments**
2. Neuesten Deploy klicken → Logs anschauen
3. Fehler debuggen oder zu GitHub pushen → Auto-Redeploy
