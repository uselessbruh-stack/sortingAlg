# UB Sort Labs

A polyglot sorting algorithm performance profiler and interactive visualizer. UB Sort Labs executes **11 sorting algorithms** across **7 programming languages** natively, benchmarks them with microsecond-precision metrics, and renders the results in a premium dark-mode dashboard with real-time animations, cross-language comparisons, and algorithmic complexity charts.

![UB Sort Labs preview](./preview.png)

---

## 🌐 Try It Live

**👉 Visit [https://ub-sortlab.vercel.app](https://ub-sortlab.vercel.app) to use UB Sort Labs in your browser — no setup required.**

The frontend is hosted on **Vercel** and the backend API is hosted on **Render** at [https://ub-sort-lab-backend.onrender.com](https://ub-sort-lab-backend.onrender.com).

> **Note:** The **History tab** is not available in the production build. It is only accessible when running the app locally in development mode. Everything else — Algorithms, Languages, and Comparisons tabs — works fully in production.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                         UB Sort Labs                                │
├─────────────────────────────┬───────────────────────────────────────┤
│      Frontend (Vercel)      │           Backend (Render)            │
│                             │                                       │
│  React 19 + Vite 8 SPA     │  Express.js REST API (Node 20)        │
│  Vanilla CSS (dark theme)   │                                       │
│  Framer Motion animations   │  ┌─────────────────────────────────┐  │
│  Recharts bar charts        │  │     Polyglot Sorting Engine     │  │
│  Web Audio API sound FX     │  │                                 │  │
│  Client-side sort animator  │  │  C · C++ · Go · Rust · C#      │  │
│                             │  │  Java · Python                  │  │
│  Axios ──── REST ──────────►│  │                                 │  │
│                             │  │  Compiled binaries + runtimes   │  │
│                             │  │  invoked via child_process      │  │
│                             │  └─────────────────────────────────┘  │
│                             │                                       │
│                             │  MongoDB (optional) ── History logs   │
└─────────────────────────────┴───────────────────────────────────────┘
```

### Monorepo Structure

```
sortingAlg/
├── backend/                    # Express.js API server
│   ├── server.js               # REST routes, polyglot executor, MongoDB models
│   ├── Dockerfile              # 6-stage multi-stage Docker build
│   ├── dist-sorting/           # Native sorting implementations
│   │   ├── c/                  #   GCC-compiled C binary
│   │   ├── cpp/                #   G++-compiled C++ binary
│   │   ├── go/                 #   Statically-compiled Go binary
│   │   ├── rust/               #   Cargo release-optimised Rust binary
│   │   ├── csharp/             #   .NET 8 self-contained executable
│   │   ├── java/               #   Compiled JAR (OpenJDK 17)
│   │   └── python/             #   Interpreted Python 3 script
│   ├── package.json
│   └── README.md               # Backend-specific documentation
├── frontend/                   # React SPA
│   ├── src/
│   │   ├── App.jsx             # Router, context provider, loading state
│   │   ├── components/         # Navigation, BarChart, Dropdown, StatsPanel
│   │   ├── pages/              # AlgorithmsTab, LanguagesTab, ComparisonsTab, HistoryTab
│   │   ├── hooks/              # useAnimation — frame-by-frame sort visualizer
│   │   └── services/           # Axios API client, Web Audio sound engine
│   ├── index.html              # Entry HTML with SEO meta tags
│   ├── vite.config.js          # Vite dev server config
│   ├── package.json
│   └── README.md               # Frontend-specific documentation
├── package.json                # Root workspace — concurrent dev scripts
├── LICENSE                     # MIT
└── Synopsis.pdf                # Project synopsis document
```

---

## Sorting Algorithms (11)

| Category | Algorithm | Average Complexity |
|---|---|---|
| Comparison-based O(n²) | Bubble Sort, Selection Sort, Insertion Sort | O(n²) |
| Comparison-based O(n log n) | Merge Sort, Quick Sort, Heap Sort, Tim Sort, Intro Sort | O(n log n) |
| Non-comparison-based | Counting Sort, Radix Sort, Bucket Sort | O(n+k) / O(nk) |

## Language Engines (7)

| Language | Build | Notes |
|---|---|---|
| **C** | `gcc -O3` | Raw benchmark baseline, near-zero runtime overhead |
| **C++** | `g++ -O3` | Modern STL-backed implementation |
| **Go** | `go build` (Go 1.21) | Static binary, monotonic high-res timer |
| **Rust** | `cargo build --release` (opt-level 3) | Zero-cost abstractions, no GC |
| **C#** | `.NET 8 SDK` → self-contained native binary | `System.Diagnostics.Stopwatch` precision |
| **Java** | Pre-compiled JAR (OpenJDK 17) | JVM runtime benchmark patterns |
| **Python** | Python 3.10+ interpreter | Interpreted language baseline |

---

## Dashboard Modules

### 1. Algorithms Tab
Test individual sorting algorithms with custom inputs. Features a client-side frame-by-frame animation engine that visually replays the sort step-by-step with sound effects (Web Audio API). Displays execution time, comparisons, swaps, and sorted-status metrics.

### 2. Languages Tab
Benchmark a single algorithm across all 7 language runtimes in parallel. Displays a comparative analysis grid and a colour-coded horizontal bar chart for instant visual performance comparison.

### 3. Comparisons Tab
Run all 11 algorithms in a single language simultaneously. Visualises time, comparisons, and swaps side-by-side to illustrate O(n log n) vs O(n²) complexity differences.

### 4. History Tab *(dev-only)*
Browse paginated sorting history stored in MongoDB. Conditionally mounted — hidden in production builds, auto-redirected via catch-all route.

---

## Getting Started

### Prerequisites
- **Node.js 18+** and npm
- **MongoDB** (optional — app degrades gracefully without it)
- Language toolchains (only needed to recompile `dist-sorting/` binaries):
  - GCC/G++, Go 1.21+, Rust 1.75+, .NET 8 SDK, JDK 17, Python 3.10+

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/sortingAlg.git
cd sortingAlg

# Install all dependencies (root + backend + frontend)
npm run install-all
```

### Development

```bash
# Start both backend (port 3000) and frontend (port 5173) concurrently
npm start
```

Or individually:

```bash
# Backend only
cd backend && npm start        # http://localhost:3000

# Frontend only
cd frontend && npm run dev     # http://localhost:5173
```

### Production Build

```bash
cd frontend && npm run build   # outputs to dist/
# Backend is production-ready as-is (runs with `node server.js`)
```

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `GET` | `/api/languages` | List supported languages and algorithms |
| `POST` | `/api/sort/:language/:algorithm` | Execute sort (body: `{ elements: [...] }`) |
| `GET` | `/api/sort/:language/:algorithm?elements=5,3,1` | Execute sort via query params |
| `POST` | `/api/compare/:algorithm` | Run one algorithm across all 7 languages |
| `POST` | `/api/algorithms/:language` | Run all 11 algorithms in one language |
| `GET` | `/api/history` | Paginated history (query: `page`, `limit`) |
| `GET` | `/api/history/language/:language` | History filtered by language |
| `GET` | `/api/history/algorithm/:algorithm` | History filtered by algorithm |
| `GET` | `/api/history/:language/:algorithm` | History filtered by both |
| `GET` | `/api/history/stats` | Aggregated usage statistics |

Input constraints: max **50 elements**, values **0–1000**.

---

## Deployment

| Layer | Provider | Strategy | URL |
|---|---|---|---|
| Frontend | **Vercel** | Static build (`dist/`) | [ub-sortlab.vercel.app](https://ub-sortlab.vercel.app) |
| Backend | **Render** | Docker Web Service (6-stage build) | [ub-sort-lab-backend.onrender.com](https://ub-sort-lab-backend.onrender.com) |
| Database | **MongoDB Atlas** *(optional)* | Cloud cluster via `MONGODB_URI` | — |

### Docker Multi-Stage Build (Backend)

The backend `Dockerfile` implements a **6-stage** build pipeline:

1. **`cpp-builder`** — GCC 12: compiles C and C++ binaries with `-O3`
2. **`go-builder`** — Go 1.21: static binary compilation
3. **`rust-builder`** — Rust 1.75: Cargo release build
4. **`csharp-builder`** — .NET 8 SDK: self-contained native single-file publish
5. **`java-builder`** — Eclipse Temurin JDK 17: compiles and packages JAR
6. **Runner** — Node 20 slim: installs Python 3 + JRE 17, copies all compiled binaries, runs Express

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | Backend server port |
| `HOST` | `0.0.0.0` | Backend bind address |
| `MONGODB_URI` | `mongodb://localhost:27017/sorting-analyzer` | MongoDB connection string |
| `NODE_ENV` | — | Set to `production` in Docker |
| `VITE_API_BASE_URL` | — | Override frontend API target |
| `VITE_BACKEND_PORT` | `3000` | Backend port for local dev |
| `FRONTEND_PORT` | `5173` | Vite dev server port |

---

## Design & UX

- **Dark mode** colour palette: curated grays (`#0d0e12`, `#161821`, `#212433`) with glowing accent signals
- **Glassmorphism** panels: `backdrop-filter: blur(16px)`, translucent borders, deep shadows
- **Micro-animations**: tab transitions, hover scale effects, CSS keyframe loaders, status pulse signals
- **Responsive**: CSS Grid (`auto-fit, minmax(300px, 1fr)`) + Flexbox — ultrawide to mobile
- **Sound effects**: Web Audio API oscillator synth — swap clicks, compare ticks, completion blips
- **Client-side sort animation**: frame-by-frame replay engine (`useAnimation` hook) with play/pause/step controls

---

## Database Schema

```
SortingHistory {
  timestamp:      Date     (indexed, auto-generated)
  language:       String
  algorithm:      String
  inputElements:  [Number]
  outputElements: [Number]
  actualTimeMs:   Number
  comparisons:    Number
  swaps:          Number
  isSorted:       Boolean
}
```

The backend operates fully without MongoDB — history endpoints return `503` and write operations are silently skipped.

---

## License

MIT — see [LICENSE](LICENSE) for details.
