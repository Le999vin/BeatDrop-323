# BeatDrop – DJ Set Builder

> Plane deine DJ-Sets mit intelligenter Uebergangsanalyse, Drag & Drop und einer Premium Liquid-Glass UI.

## Features

### Must-have ✅
- **Track-Bibliothek** (CRUD): Tracks mit BPM, Tonart (Camelot), Energie, Genre verwalten
- **Set-Verwaltung** (CRUD): DJ-Sets erstellen, bearbeiten, loeschen
- **Set Builder**: 3-Panel-Layout mit Drag & Drop Reorder
- **Uebergangsanalyse**: BPM-, Tonart- und Energie-Kompatibilitaet fuer jeden Uebergang
- **Energie-Kurve**: Visuelles Diagramm des Energieverlaufs im Set
- **CSV-Export**: Setlist als CSV herunterladen
- **Smart Order**: Automatische Sortierung fuer optimale Uebergaenge

### Should-have ✅
- Liquid Glass UI mit Dark Theme
- Dynamic Island Navigation
- Responsive Layout
- Validierung mit Zod
- Unit Tests (43 Tests)

### Could-have (Zukunft)
- Spotify/Rekordbox Import
- Audio-Vorschau
- Mehrere Benutzer
- Set-Duplikation
- Erweiterte Filter (Tags, Dauer)

## Tech Stack

| Technologie | Version | Zweck |
|---|---|---|
| Next.js (App Router) | 16.x | Framework |
| TypeScript | 5.x | Typsicherheit |
| TailwindCSS | 4.x | Styling |
| shadcn/ui | latest | UI-Komponenten |
| Drizzle ORM | 0.45.x | Datenbank-ORM |
| @neondatabase/serverless | 1.x | Postgres-Verbindung |
| Zod | 4.x | Validierung |
| @dnd-kit | 6.x | Drag & Drop |
| Recharts | 3.x | Diagramme |
| Vitest | 4.x | Unit Tests |

## Setup (Lokal)

### Voraussetzungen
- Node.js 18+
- npm
- Postgres-Datenbank (Neon empfohlen)

### Installation

```bash
# 1. Repository klonen
git clone <repo-url>
cd project-232-V2

# 2. Abhaengigkeiten installieren
npm install

# 3. Umgebungsvariablen konfigurieren
cp .env.local.example .env.local
# POSTGRES_URL in .env.local eintragen

# 4. Datenbank-Schema erstellen
npm run db:push

# 5. Entwicklungsserver starten
npm run dev

# 6. Browser oeffnen
open http://localhost:3000
```

## Vercel Deployment

1. Repository auf GitHub pushen
2. Projekt in Vercel importieren
3. Postgres via Vercel Marketplace (Neon) hinzufuegen
4. Umgebungsvariablen werden automatisch gesetzt
5. Deployen
6. Fuer lokale Entwicklung mit Prod-DB: `npx vercel env pull .env.local`

## Umgebungsvariablen

| Variable | Erforderlich | Beschreibung | Beispiel |
|---|---|---|---|
| `POSTGRES_URL` | Ja | Postgres Connection String | `postgresql://user:pass@host/db?sslmode=require` |

## Datenmodell

```
Track ──< SetItem >── Set
```

### Track
- `id` (UUID, PK)
- `title` (Text, erforderlich)
- `artist` (Text, erforderlich)
- `bpm` (Integer, 60-200)
- `key` (Text, Camelot: 1A-12A, 1B-12B)
- `energy` (Integer, 1-10)
- `genre` (Text, optional)
- `durationSec` (Integer, optional)
- `notes` (Text, optional)
- `tags` (JSONB, optional)
- `createdAt`, `updatedAt` (Timestamps)

### Set
- `id` (UUID, PK)
- `name` (Text, erforderlich)
- `date` (Date, optional)
- `vibe` (Text: warmup/peak/sunrise/afterhours)
- `description` (Text, optional)
- `createdAt`, `updatedAt` (Timestamps)

### SetItem (Verknuepfung)
- `id` (UUID, PK)
- `setId` (UUID, FK → Set)
- `trackId` (UUID, FK → Track)
- `position` (Integer, unique pro Set)
- `cueNotes`, `transitionNote` (Text, optional)
- `createdAt`, `updatedAt` (Timestamps)

## Drizzle Workflow

```bash
# Schema direkt anwenden (Entwicklung)
npm run db:push

# Migrationen generieren
npm run db:generate

# Migrationen ausfuehren
npm run db:migrate

# Datenbank-Browser
npm run db:studio
```

## Mixing-Regeln

### BPM-Bewertung (0-40 Punkte)
| Delta | Punkte | Bewertung |
|---|---|---|
| 0 | 40 | Identisch |
| 1 | 38 | Sehr gut |
| 2 | 35 | Gut (Grenze "best") |
| 3 | 28 | Akzeptabel |
| 4 | 22 | Spuerbar |
| 5 | 15 | Grenze "ok" |
| 6 | 8 | Schwierig |
| 7 | 4 | Sehr schwierig |
| 8+ | 0 | Nicht empfohlen |

### Tonart-Bewertung (Camelot, 0-40 Punkte)
| Regel | Punkte | Beispiel |
|---|---|---|
| Gleiche Tonart | 40 | 8A → 8A |
| Benachbart (±1) | 35 | 8A → 9A, 12A → 1A |
| Parallel (Dur/Moll) | 30 | 8A → 8B |
| Inkompatibel | 0 | 8A → 10A |

### Energie-Bewertung (0-20 Punkte)
| Sprung | Punkte | Bewertung |
|---|---|---|
| 0 | 20 | Gleich (fliessend) |
| ±1 | 18 | Subtil (ideal) |
| ±2 | 14 | Spuerbar |
| ±3 | 8 | Signifikant |
| ±4+ | 2 | Harter Sprung |

### Gesamtbewertung (0-100)
- **80-100**: Perfekt ✅
- **55-79**: Ok ⚠️
- **0-54**: Risky ❌

## Testing

```bash
# Alle Tests ausfuehren
npm test

# Tests im Watch-Modus
npm run test:watch
```

### Test-Abdeckung
- `mix-engine.test.ts`: BPM, Tonart, Energie, Uebergangs-Scoring (31 Tests)
- `smart-order.test.ts`: Sortier-Algorithmus (6 Tests)
- `csv.test.ts`: CSV-Export (6 Tests)

## Verfuegbare Scripts

| Script | Beschreibung |
|---|---|
| `npm run dev` | Entwicklungsserver starten |
| `npm run build` | Produktions-Build |
| `npm start` | Produktionsserver starten |
| `npm test` | Unit Tests ausfuehren |
| `npm run lint` | ESLint ausfuehren |
| `npm run db:push` | Schema anwenden |
| `npm run db:generate` | Migrationen generieren |
| `npm run db:migrate` | Migrationen ausfuehren |
| `npm run db:studio` | Drizzle Studio oeffnen |

## Zukuenftige Verbesserungen

- [ ] Spotify API Integration fuer Track-Import
- [ ] Audio-Vorschau mit Waveform-Anzeige
- [ ] Benutzer-Authentifizierung
- [ ] Set-Duplikation
- [ ] Erweiterte Filter (Tags, Dauer-Bereich)
- [ ] Drag & Drop von Bibliothek direkt ins Set
- [ ] Keyboard Shortcuts
- [ ] PWA-Support fuer Offline-Nutzung
- [ ] Dark/Light Theme Toggle

## Lizenz

MIT
# BeatDrop-323
