# webui-app-self-assessment

Self-contained browser tools for structured self-assessment. No build step, no
dependencies, no network requests — each tool is a single HTML file you open
directly in a browser.

## Contents

| File | Description |
| --- | --- |
| `index.html` | S.H.A.D.O.W. — a scored self-assessment across eight life domains |

## S.H.A.D.O.W.

A terminal-styled assessment covering physical, financial, professional,
social, romantic, time, character, and environment domains. Seven statements
per domain scored 1–5, plus written probe questions, producing a composite out
of 280 with an automatic band and a binding-constraint readout naming the two
weakest domains.

Supporting sections: baseline telemetry (16 measured figures), external
verification from three sources, and a signed closing declaration.

Three sessions — Day 001, Day 030, Day 060 — each stored separately, with later
sessions showing a delta against the Day 001 baseline.

### Data handling

Responses are stored client-side only and never leave the browser. Persistence
uses `window.storage` when a host provides it, falls back to `localStorage`,
and falls back again to an in-memory object if both are unavailable — in that
last case data is lost on reload, so use EXPORT for a durable copy.

- **EXPORT** writes all three sessions to a JSON file
- **IMPORT** restores from that file
- **WIPE SESSION** clears the active session only
- **PRINT / PDF** renders a light-theme printable version

## Usage

Clone the repository and open `index.html` in a browser, or serve the directory
over HTTP:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000/
