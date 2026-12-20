# NHBS — National Digital Banking Unit

**NHBS (Non-Human Banking System)** is an interactive, client-side web prototype simulating a **National Digital Banking Unit (DBU)** portal. Built with vanilla HTML, CSS, ES modules JavaScript, and **Vite 6**, it features 12 integrated banking, security, tax, lending, wealth, and accessibility views inside a warm light-cream glassmorphic interface.

**Live Demo:** [nhbs-banking-interface.vercel.app](https://nhbs-banking-interface.vercel.app)

> **Disclaimer:** This repository is a **frontend prototype and simulation** for demonstration purposes. All banking records, biometric scans, eKYC tokens, EXIF GPS metadata, door telemetry, tax filings, loan sanctions, and network badges (`TLS 1.3 | 12ms`) are simulated locally in the browser with synthetic placeholder data. No real Aadhaar numbers, financial accounts, backend servers, or external banking APIs are used.

---

## Features & Modules (12 Views)

| # | View / Module | ID | Description |
|---|---|---|---|
| 1 | **Customer Onboarding & Biometric Gate** | `#onboarding-overlay` | Identity form with PAN pattern validation (`[A-Z]{5}[0-9]{4}[A-Z]{1}`), voice onboarding help, simulated eKYC fingerprint scan, synthetic token generation (`[Aadhaar_eKYC_Token_Verified_NHBS2026_<HEX>]`), and dual sliding gate animation. |
| 2 | **Tax Framework Selection Modal** | `#tax-framework-modal` | Native `<dialog>` for choosing between **Option A** (AI Tax Filing Engine / annual ITR) and **Option B** (Spending Micro-Tax Engine / continuous GST auto-debit). |
| 3 | **National Digital DBU Dashboard** | `#view-dashboard` | Active credential matrix, live clock, benchmark chips (24K Gold rate benchmark, property guideline rate, RBI repo rate), and quick-launch cards for 8 core services. |
| 4 | **Servo Gate Telemetry & Door Controls** | `#view-doors` | Interactive dual sliding door simulator with laser boundary grid, manual open/close toggle, actuator diagnostics (`420 Bar`, firmware `NHBS-G2-v4.1`), spoken status readout, and periodic sensor logs (every 10 seconds after verification). |
| 5 | **Multilingual Voice AI Center** | `#view-voice` | Browser **Web Speech API** (`speechSynthesis`) hub supporting **English (`en-US`)**, **Tamil (`ta-IN`)**, and **Hindi (`hi-IN`)** with Unicode script auto-detection, waveform animation, custom text-to-speech, and 4 localized broadcast presets. |
| 6 | **AI Help Desk & Intent Router** | `#view-chatbot` | Regex-based natural-language intent classifier with suggestion chips that identifies user requests and auto-routes the console to the matching module after a simulated delay, with spoken response playback. |
| 7 | **AI Tax Management & ITR Ledger** | `#view-taxation` | Annual tax ledger summary (Gross Inflow `₹8,50,000`, Deductions `-₹1,50,000`, Taxable Base `₹7,00,000`, Net Tax Due `₹32,500`), 1-click filing that debits the active balance, and digital receipt generation (`#ITR-2026-98124`). |
| 8 | **Spending Micro-Tax Engine** | `#view-microtax` | Interactive spend simulator covering 6 GST slabs (**28%**, **18%**, **12%**, **5%**, **3%**, **0%**). In **Option B**, base cost + GST are debited immediately; in **Option A**, only base cost is debited and tax is logged as deferred. |
| 9 | **AI Wealth & Portfolio Advisor** | `#view-wealth` | Allocates monthly savings into a 3-tier split model — **40% Fixed Deposits**, **30% Sovereign Gold Bonds**, and **30% Index Mutual Funds** — with animated bars and voice breakdown. |
| 10 | **Geotagged Property Loan System** | `#view-loan` | Sample/drag-and-drop slots for title deed (`.PDF`) and survey photo (`.JPG`), simulated EXIF GPS scan, live property valuation (`area × rate`), **strict 50% LTV cap**, EMI calculator (`1–15` years at `8.50% p.a.`), and digital sanction memorandum (`#LAP-2026-88421`) with English, Tamil, and Hindi voice readout. |
| 11 | **Aadhaar Biometric Vault Locker** | `#view-vault` | Two-step simulated locker access (`#HF-2026-COIMBATORE`) combining a 4-digit PIN pad (default: `1234`) and fingerprint verification to toggle `LOCKED` / `UNLOCKED` state across the app. |
| 12 | **National DBU Audit Ledger** | `#view-audit` | Real-time timestamped event terminal logging color-coded entries across `SYSTEM`, `SECURITY`, `TAX`, `TRANSACTION`, and `VAULT` categories. |

### Top Bar & Global Controls

- **Inline Balance Editor:** Click the **Bank Balance** card in the header to update the simulated balance live (`Enter` to save, `Escape` to cancel; logged to the Audit Ledger and announced via TTS).
- **Live Metrics:** Displays current balance (`en-IN` INR formatting), **Tax Debited Pool**, and active **Tax Framework** (`OPTION A` / `OPTION B`).
- **Voice Controls:** Global `Voice: ON / OFF` mute toggle, floating **Stop Audio** button while speech is active, and automatic speech cancellation on view navigation.
- **Responsive Layout:** Adapts across desktop, tablet, and mobile viewports with CSS `@media` breakpoints (`1280px`, `1024px`, `900px`, `640px`).

---

## Tech Stack

- **Markup:** HTML5 with inline SVGs and SVG favicon (`index.html`, 1,342 lines)
- **Styling:** CSS3 custom properties, glassmorphism, animations, and responsive `@media` breakpoints (`style.css`, 3,372 lines)
- **Logic:** Vanilla JavaScript ES Modules (`app.js`, 1,350 lines)
- **Build Tool:** [Vite](https://vite.dev/) `^6.1.0` (`devDependency` only — zero runtime dependencies)
- **Browser APIs:** Web Speech API (`window.speechSynthesis`), HTML `<dialog>`, `Intl.NumberFormat` (`en-IN`)
- **Typography:** Google Fonts — `Inter`, `Orbitron`, `Share Tech Mono`

---

## Project Structure

```text
nhbs-banking-interface/
├── .gitignore
├── app.js              # Application state, TTS engine, intent router, calculators & DOM handlers
├── index.html          # Markup for all 12 views, inline SVGs, and font imports
├── package.json        # Project metadata and Vite scripts
├── package-lock.json   # Dependency lockfile
├── README.md           # Project documentation
└── style.css           # Light-cream National DBU design system & animations
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended for Vite 6) and `npm`

### Installation & Local Development

```bash
# Clone the repository
git clone https://github.com/MOHAMMAD-SAMEER-A/nhbs-banking-interface.git
cd nhbs-banking-interface

# Install dev dependencies (Vite)
npm install

# Start the development server (accessible on localhost:5173 and local network)
npm run dev
```

### Available Scripts

| Command | Script | Description |
|---|---|---|
| `npm run dev` | `vite --host 0.0.0.0 --port 5173` | Starts the Vite dev server on port `5173`. |
| `npm run build` | `vite build` | Bundles the application for production into `dist/`. |
| `npm run preview` | `vite preview` | Previews the production build locally. |

---

## Quick Walkthrough (Demo Defaults)

1. **Onboarding:** Default pre-filled profile (`Mohammad Sameer A`, `SB-IND-9874102938`, `ABCDE1234F`, starting balance `₹2,48,500`). Tap the fingerprint ring to simulate eKYC verification and open the entry gate.
2. **Tax Framework:** Choose **Option A** (annual ITR) or **Option B** (continuous micro-tax auto-debit) and click **Secure Initialization**.
3. **Vault Locker:** Enter default PIN `1234`, press **ENTER**, then click the fingerprint scanner to toggle lock state.
4. **Property Loan:** Click **Load Sample Deed** and **Load Sample Photo** to simulate EXIF verification and unlock **Generate Digital Sanction Letter**.
5. **AI Help Desk:** Try prompts like `"file tax"`, `"luxury spend"`, `"apply for a property loan"`, `"open vault"`, `"invest"`, `"open gate"`, or `"show audit logs"`.
6. **Voice Hub:** Switch between **English**, **Tamil**, and **Hindi** (voice availability depends on the operating system/browser installed voices).

---

## Author

- **MOHAMMAD-SAMEER-A** — [GitHub](https://github.com/MOHAMMAD-SAMEER-A)
