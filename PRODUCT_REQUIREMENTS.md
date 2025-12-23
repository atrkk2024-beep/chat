# Photo Compliance Service — Product Requirements

## 1) Product goal and key principles

### 1.1 Goal

User uploads any photo → service automatically adapts it to the selected document requirements → outputs:

- **ready-to-submit file** (JPEG/PNG) for online submission
- **A4 sheet** with cutting grid (for printing and cutting)
- **compliance report** (checklist + warnings/errors)

### 1.2 Processing principles (mandatory)

1. **Identity-safe**: no changes to facial features/age/proportions/expression. Allowed only: alignment, cropping, background, light/color within natural range, noise/sharpness. (Include as “hard rules” in both prompt and validation.)
2. **Predictable standardization**: geometry (head size/eye line/margins) via algorithms; neural model only for “soft” improvements (background/light/noise) and strictly as edits of the original.
3. **Privacy by default**: photos auto-deleted by TTL; “processing without storage” as an option.

---

## 2) Roles and scenarios

### 2.1 Roles

- **Guest**: basic processing + download after payment (or watermarked preview).
- **User (account)**: order history, re-downloads within storage period.
- **Admin**: manage document presets, pricing, limits, logs, manual review for disputes, refunds.

### 2.2 Core flow (must-have)

1. Select document/country (preset)
2. Upload photo
3. Auto quality check + hints (if poor → suggest retake)
4. Processing (pipeline)
5. Preview result + compliance checklist
6. Payment (if paid) → download files

---

## 3) Document presets (data-driven)

Presets are core: requirements differ by document/region. For popular documents add **official requirement sources** (store links + last-verified date in admin).

Minimum MVP set:

- РФ: паспорт/загран (sources: Госуслуги/МВД)
- Schengen: 35×45 (minimum as preset)
- US visa: digital requirements + strict “no appearance change” rule
- UK: digital photo (GOV.UK rules)
- Universal formats: 3×4, 4×6, 5×5

### 3.1 Preset schema (example)

```json
{
  "id": "us_visa",
  "title": "US Visa (Digital)",
  "output": {
    "format": "JPEG",
    "color_space": "sRGB",
    "dpi": 300,
    "background": "#FFFFFF",
    "max_kb": 240
  },
  "geometry": {
    "target_px": { "w": 600, "h": 600 },
    "head_height_ratio": { "min": 0.50, "max": 0.70 },
    "eye_line_y_ratio": { "min": 0.45, "max": 0.55 },
    "top_margin_ratio": { "min": 0.05, "max": 0.12 }
  },
  "rules": {
    "allow_smile": "neutral_only",
    "allow_glasses": "limited",
    "allow_headwear": "restricted",
    "allow_retouch": "no_appearance_change"
  },
  "sources": [
    { "title": "US Dept of State Photo Requirements", "url": "<store in admin>", "last_verified": "2025-12-01" }
  ]
}
```

---

## 4) Processing pipeline (strict)

### 4.1 Input requirements

- Formats: JPEG/PNG/HEIC (convert HEIC on backend)
- Limits: max 20MB, min 600×600 (higher for some presets)
- If multiple faces → ask user to select face (UI) or reject

### 4.2 Pipeline stages

**Stage A — Precheck (before neural model)**

1. Face detection + keypoints (eyes/nose/chin)
2. Evaluate:
   - sharpness
   - exposure (over/under)
   - head rotation/tilt
   - closed eyes
   - occlusions (hair on face, mask, heavy shadows)
   - background uniformity
3. Decision:
   - “OK → process”
   - “Retake needed” (show reasons + how to fix)
   - “Auto-fix possible” (e.g., background/light)

**Stage B — Geometry (algorithmic)**

- Align by eye line
- Crop to preset:
  - head/face within allowed ratios
  - margins
  - eye position
- Normalize to pixel size/aspect ratio

**Stage C — NAnO-BANANA model (edit-only)**

Tasks:

- person segmentation (if clean background needed)
- remove background dirt/shadows
- gentle exposure/white balance correction
- light denoise/sharpen

Hard bans:

- changes to facial features, makeup effects, hair/face shape
- “rejuvenation”, “beauty”, heavy skin smoothing
- expression changes (smile/teeth)

**Stage D — Post-validation**

Re-check preset rules:

- geometry within tolerances
- background color valid
- identity unchanged (see below)
- file size/format/DPI

**Stage E — Export**

- JPEG (quality 88–92) + PNG optional
- A4 sheet: PDF or PNG 2480×3508px (A4@300dpi) with grid + cut marks
- Metadata: sRGB profile

### 4.3 Identity-safe verification (mandatory)

- Compare face embeddings before/after (FaceID similarity) → threshold e.g. 0.85–0.92 (tune by tests)
- If below threshold → mark “Appearance change risk” and:
  - re-run with stricter settings, or
  - warn user and offer “no neural network” option (algorithms only)

---

## 5) NAnO-BANANA API integration

Provider-agnostic implementation to allow switching between official Gemini API and third-party “NanoBanana API” without rewrites.

### 5.1 Option 1 — Official Gemini API (baseline)

- Models: `gemini-2.5-flash-image` and `gemini-3-pro-image-preview` (for complex edits, slower/costlier)
- Call: `models.generateContent` (image edit via parts/inline_data), keep API key server-side

### 5.2 Option 2 — Third-party NanoBanana API (tasks + polling)

- POST “create task” → `taskId`
- GET “status/result” → status + result links/bytes

### 5.3 Provider interface (contract)

```ts
interface ImageProvider {
  editImage(input: Buffer, prompt: string, params: ProviderParams): Promise<ProviderResult>;
}

type ProviderResult = {
  outputImage: Buffer;
  meta: { model: string; latencyMs: number; cost?: number; providerRequestId?: string };
};
```

### 5.4 Standard safe prompt (template)

Store versioned prompt; update via admin; log prompt version.

- “Preserve face and appearance without changes”
- “Allowed only: even background, remove background shadows, slight exposure balance, remove noise”
- “Forbidden: beauty effects, changes to face/skin/eyes/hair/expression”
- Include “retouch strictness” parameter: Off/Low/Medium (Medium still no beauty)

---

## 6) Backend API (your server)

### 6.1 Endpoints

1. `POST /api/presets` — list presets (public)
2. `POST /api/upload` — upload photo (returns `uploadId`)
3. `POST /api/process` — start processing:
   - input: `uploadId`, `presetId`, `retouchLevel`, `outputPack` (digital, print, both)
   - output: `jobId`
4. `GET /api/process/{jobId}` — status:
   - `queued | running | needs_reshoot | done | failed`
   - progress, error/warning list
5. `GET /api/result/{jobId}` — download result (after payment/auth)
6. `POST /api/payment/webhook` — payment webhooks

### 6.2 Statuses and errors

- `needs_reshoot`: include reasons + recommendations (templated)
- `failed`: code + traceId for support
- User sees friendly message; developers get detailed logs

---

## 7) Storage and data lifecycle

### 7.1 Storage

- Object storage (S3-compatible): `raw/`, `processed/`, `prints/`
- DB (PostgreSQL): jobs, users, payments, presets, audit logs

### 7.2 TTL/deletion

- Default: delete raw + results after **24 hours**
- Account option: store 7/30 days (paid) — opt-in
- Logs stored without images (metadata + hashes only)

---

## 8) Frontend (pages and UI)

### 8.1 Pages

- Home (document selection, benefits, before/after, FAQ)
- Preset selection (search, filter by country/type)
- Upload + quality check (tips)
- Processing screen (progress, status)
- Result: preview + checklist + download buttons
- Payment
- Account (history, re-downloads within TTL)
- Privacy/deletion policy

### 8.2 UX details (recommended)

- Before processing show “what will be done” (background/crop/quality)
- Always offer a toggle:
  - **“Strict document compliance (recommended)”**
  - “No neural network (crop/align only)” for disputes
- Mobile-first support

---

## 9) Security and anti-abuse

- Provider API keys server-side only; secrets in vault/.env; rotation
- Rate limiting (by IP + userId)
- Virus/malware scan on upload (signatures/content-type)
- Prevent public access to uploaded docs:
  - downloads only via authorized session and short-lived links
- Logs: no raw images or explicit PII

---

## 10) Non-functional requirements (SLO)

- P95 time “upload → ready”:
  - Flash mode: ≤ 20–40s (depends on provider), show progress
- Availability: 99.5%+
- Horizontal scaling for workers (job queue)

---

## 11) Observability

- Trace `jobId` → `providerRequestId`
- Metrics:
  - conversion “upload → result”
  - share of `needs_reshoot`
  - share of “identity mismatch”
  - average processing cost
  - provider errors/timeouts
- Alerts on rising fail-rate and latency

---

## 12) QA and acceptance criteria

### 12.1 Tests

- Unit: crop geometry (eyes/head/margins)
- Integration: provider (mocks + 1–2 E2E on test account)
- Regression: 100 test photos → stable results

### 12.2 MVP acceptance criteria

1. For each preset, output:
   - matches geometry and export format
   - passes post-validation
2. Identity-safe:
   - similarity above threshold in 95%+ cases
   - fallback/alerts when below
3. TTL deletion verified (files removed; logs prove)
4. Payment/download secure (no link leaks)

---

## 13) Deliverables

1. Frontend/backend repos + infrastructure (IaC)
2. Preset admin panel (CRUD + version + sources)
3. Provider layer (Gemini baseline; second provider optional)
4. Job queue + processing workers
5. Export system (JPEG/PNG + A4 PDF/PNG)
6. Logs, metrics, dashboards

---

## Market availability note

If the target market is РФ, plan for provider switching/routing by region (official access/payment may be limited, so a fallback provider is useful).
