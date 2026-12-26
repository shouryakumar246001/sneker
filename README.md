# Sneaker Authenticity Checker

Responsive web application for checking sneaker authenticity indicators through a guided product-inspection flow with instant visual feedback.

## Features

- **Landing & Live Feed:** Overview of the authenticity verification workflow (`Landing.tsx`, `LiveFeed.tsx`, `Pricing.tsx`)
- **Guided Inspection Flow:** Structured check interface (`CheckInterface.tsx`)
- **Scanning & Results:** Simulated scanning state and structured authenticity result view (`ScanningView.tsx`, `ResultView.tsx`)

## Tech Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS
- **Animation & Icons:** Framer Motion, Lucide React
- **Backend / Client SDK:** `@supabase/supabase-js`

## Getting Started

```bash
npm install
npm run dev
```

### Other Scripts

```bash
npm run typecheck   # TypeScript type check
npm run lint        # ESLint check
npm run build       # Production Vite build
npm run preview     # Preview production build
```
