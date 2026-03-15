# Render.com Deployment Guide

## Setup für Render.com

Dieses Projekt ist ready to deploy auf Render.com.

### Schritt 1: GitHub Repo erstellen

```bash
cd /Users/reneanderlohr/KI-Projekte/PR-Puls\ render
git init
git add .
git commit -m "Initial commit: PR-Puls mit Render-Deployment"
# Push zu GitHub (Repository erstellen und URL einfügen)
git remote add origin <DEIN_REPO_URL>
git push -u origin main
```

### Schritt 2: Auf Render.com deployen

1. **Render.com** öffnen → Sign up/Login
2. **Dashboard** → **New +** → **Web Service**
3. GitHub repo verbinden:
   - "Connect a repository" → `PR-Puls render` wählen
   - Authorize Render.com
4. **Service Settings**:
   - **Name**: `pr-puls` (oder beliebig)
   - **Environment**: `Node`
   - **Region**: `Frankfurt` (oder näher)
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Free (0.50 $ CPU Credits/Monat genug)
5. **Deploy** klicken

### Schritt 3: URLs nutzen

Nach Deploy erhältst du:
- **Dashboard**: `https://pr-puls.onrender.com/dashboard.html`
- **Input**: `https://pr-puls.onrender.com/input.html`

Beide Fenster öffnen → BroadcastChannel funktioniert automatisch.

## Besonderheiten

✅ **Localhost Testing**:
```bash
npm install
npm start
# Öffne browser: http://localhost:3000/input.html + dashboard.html
```

✅ **BroadcastChannel**: Funktioniert, weil beide HTMLs gleiche Origin haben
✅ **localStorage**: Persistent pro Browser (F5-safe)
✅ **CSV Export**: Button unten rechts im Dashboard
✅ **Reset**: Alle Daten löschen mit Bestätigung

## Falls App nach einiger Zeit inaktiv wird

Render.com stellt Free Tier Services nach 15 Min Inaktivität in den Ruhemodus.
→ Erste Anfrage nach kurzer Verzögerung aktiv, dann normal schnell.

Bei häufiger Nutzung upgraden auf Starter Plan (5 $/Monat) für Always-On.
