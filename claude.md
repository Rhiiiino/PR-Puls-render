# PR-Puls — Interaktives Stimmungsbarometer

## Überblick

PR-Puls ist ein interaktives Stimmungsbarometer für den Personalrat-Messestand.  
Das System läuft **komplett lokal** im Browser auf einem Notebook mit zwei Bildschirmen — **kein Backend, keine Datenbank**.

## Architektur

Zwei separate HTML-Dateien kommunizieren über die **BroadcastChannel API** in Echtzeit:

```
┌──────────────────┐     BroadcastChannel      ┌──────────────────┐
│   input.html     │ ──── 'pr-puls' ──────────▶│  dashboard.html  │
│  (Tablet/Touch)  │    { frage, wert }         │   (TV/Beamer)    │
└──────────────────┘                            └──────────────────┘
```

## Dateien

| Datei | Zweck |
|---|---|
| `input.html` | Eingabe-Wizard mit 3 Fragen (SPA, Vollbild, Touch-optimiert) |
| `dashboard.html` | Live-Dashboard mit Chart.js Balkendiagrammen |

### input.html — Der Eingabe-Wizard

- **3-Fragen-Wizard**: Homeoffice, IT-Ausstattung, Kantine
- **Antwortmöglichkeiten**:
  - Homeoffice & Kantine: Sehr wichtig / Neutral / Unwichtig
  - IT-Ausstattung: Sehr zufrieden / Neutral / Sehr unzufrieden
- **Verhalten**: Bei Klick → BroadcastChannel senden → nächste Frage einsliden
- **Danke-Screen**: Nach Frage 3, mit 5-Sekunden-Countdown, dann Auto-Reset
- **Raw Data**: Speichert jeden Besucher-Durchlauf in `localStorage` (`pr_puls_raw_data`)
- **RESET-Listener**: Reagiert auf Reset-Events vom Dashboard

### dashboard.html — Das Live-Dashboard

- **3 Balkendiagramme** via Chart.js (CDN), eins pro Frage
- **BroadcastChannel-Listener**: Empfängt Stimmen und aktualisiert Charts in Echtzeit
- **Persistenz (F5-sicher)**: Speichert Zählerstände in `localStorage` (`pr_puls_chart_data`)
- **Admin-Buttons** (unten rechts):
  - 📥 **Export**: CSV-Download aus `pr_puls_raw_data` (eine Zeile pro Besucher)
  - 🗑 **Reset**: `confirm()` → Charts auf 0, localStorage leeren, RESET-Event senden
- **Live-Badge** mit pulsierendem Punkt
- **Stimmen-Zähler** (gesamt + pro Frage)

## Verwendung

### Setup (2-Fenster auf einem Notebook)

1. Beide Dateien über einen lokalen Server öffnen (z.B. `npx serve .`):
   ```bash
   cd /Users/reneanderlohr/KI-Projekte/PR-Puls
   npx -y serve .
   ```
2. **Fenster 1** (Tablet/Eingabe): `http://localhost:3000/input.html`
3. **Fenster 2** (TV/Beamer): `http://localhost:3000/dashboard.html`

> **Wichtig:** Beide Fenster müssen im selben Browser und unter der gleichen Origin laufen, damit der BroadcastChannel funktioniert.

### Hinweis zu `file://`

Die BroadcastChannel API funktioniert **nicht** bei `file://`-URLs. Immer einen lokalen HTTP-Server verwenden.

## Datenformat (BroadcastChannel)

Kanal-Name: `pr-puls`

### Stimmen-Events (input → dashboard)
```json
{
  "frage": "homeoffice" | "it_ausstattung" | "kantine",
  "wert": "sehr_wichtig" | "neutral" | "unwichtig" | "sehr_zufrieden" | "sehr_unzufrieden"
}
```

### Reset-Event (dashboard → input)
```json
{ "type": "RESET" }
```

## localStorage Keys

| Key | Inhalt |
|---|---|
| `pr_puls_chart_data` | Aggregierte Zählerstände aller Charts (JSON) |
| `pr_puls_raw_data` | Array mit einem Eintrag pro Besucher-Durchlauf (JSON) |

## Technologien

- **HTML/CSS/JS** — Vanilla, keine Frameworks
- **Chart.js 4.x** via CDN
- **BroadcastChannel API** — Echtzeit-Kommunikation zwischen Tabs
- **Google Fonts (Inter)** — Moderne Typografie

## Fragen anpassen

Um Fragen zu ändern, bearbeite die `.slide`-Blöcke in `input.html` und die entsprechenden `data`-Keys + Chart-Cards in `dashboard.html`. Die Schlüssel (`frage`-Werte und `data`-Objekt-Keys) müssen übereinstimmen.
