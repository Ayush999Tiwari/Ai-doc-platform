# Earnings Intelligence Portal

AI-powered earnings call analysis tool built with **Next.js 15 + TypeScript + Tailwind CSS + Claude API**.

## Features

- 📄 **Document Upload** — Supports PDF, TXT, and Markdown transcripts
- 🤖 **Claude-powered extraction** — LLM analysis with structured JSON output
- 📊 **6 analytical dimensions**:
  - Management tone & confidence assessment (with rationale)
  - Key positives (3–5 items)
  - Key concerns/risks (3–5 items)
  - Forward guidance (revenue, margin, CapEx + other)
  - Capacity utilization trends
  - Growth initiatives
  - Notable direct quotes
- ⚠️ **Data quality warnings** — Analyst notes when data is missing or ambiguous
- 🎨 **Polished dark UI** — Editorial design with Fraunces + DM Sans typography

## Setup

### 1. Clone and install dependencies

```bash
cd earnings-portal
npm install
```

### 2. Set your Anthropic API key

```bash
cp .env.example .env.local
# Edit .env.local and set your key:
# ANTHROPIC_API_KEY=sk-ant-...
```

### 3. Run the dev server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Architecture

```
earnings-portal/
├── app/
│   ├── page.tsx                 # Main UI with upload + result states
│   ├── layout.tsx               # Root layout with fonts
│   ├── globals.css              # Tailwind + custom animations
│   └── api/
│       └── analyze/
│           └── route.ts         # POST /api/analyze — handles file + calls Claude
├── components/
│   ├── UploadZone.tsx           # Drag-and-drop file upload
│   ├── AnalysisResults.tsx      # Full results layout
│   ├── ToneBadge.tsx            # Tone + confidence visualization
│   ├── SectionCard.tsx          # Reusable card with colored accent
│   ├── BulletList.tsx           # Color-coded bullet list
│   ├── GuidanceTable.tsx        # Forward guidance table
│   ├── DataQualityBanner.tsx    # Analyst warnings banner
│   └── LoadingState.tsx         # Animated processing indicator
├── lib/
│   └── claude.ts                # Anthropic SDK + structured prompt
└── types/
    └── analysis.ts              # EarningsAnalysis TypeScript types
```

## Design Decisions

### LLM Extraction Strategy
- Single Claude API call with a detailed system prompt requesting strict JSON output
- JSON fences are stripped to handle occasional markdown wrapping
- The prompt explicitly instructs Claude to never hallucinate — only extract what is present
- Documents are truncated at 80,000 characters to stay within context limits

### Handling Missing Data
- Each field has a fallback ("Not provided", empty arrays)
- `dataQuality.warnings` surfaces missing sections directly in the UI
- `notableQuotes` only renders if present — no empty state clutter

### Multi-year / Multiple Documents
- Currently analyzes one document per session
- Period extraction from transcript naturally handles any reporting period

## Production Considerations

- Add rate limiting on `/api/analyze`
- Add authentication (NextAuth.js / Clerk)
- Store results in a database (Supabase / Postgres) for analyst history
- Export to PDF/Excel via a dedicated export route
- Stream Claude responses for faster perceived performance
