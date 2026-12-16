# Swadesh & Sonika — Wedding Celebrations

An interactive digital wedding invitation for **Swadesh & Sonika** (26 November – 03 December 2026, Unnao), featuring an opening monogram overlay, background music toggle, event schedule with calendar links, venue directions, live countdown, and RSVP actions.

## Screenshots

### Opening Monogram Overlay
![Opening Monogram Overlay](screenshots/cover-overlay.png)

### Hero Banner & Invitation
![Hero Banner and Invitation](screenshots/hero-invitation.png)

### Celebrations & Venues
![Celebrations and Venues](screenshots/celebrations-venues.png)

## Features

- **Opening Invitation Overlay:** Monogram `S & S`, `"श्री गणेशाय नमः"`, and `"OPEN INVITATION"` reveal.
- **Navigation & Audio:** Quick links to `CELEBRATIONS`, `THE VENUES`, `RSVP`, plus a `Pause music` / audio toggle.
- **01 · The Invitation (`शुभ विवाह`):** Family welcome note (*"Two families, one beautiful beginning."*).
- **02 · The Celebrations:** 6 event cards (Engagement, Haldi, Mehendi, Sangeet, Baraat, The Wedding) with dates, venues, and `ADD TO CALENDAR ↗` links.
- **03 · Find Your Way:** 3 venue cards (Sundar Palace, Yadav Niwas, Unnao Heera Garden) with Google Maps `Directions ↗` links and a live countdown timer.
- **04 · Your Presence (RSVP):** `Joyfully accept`, `With regret`, and `Share this invitation ↗` actions, plus a `BACK TO TOP` footer.

## Project Structure

```text
wedding-card/
├── index.html                    # Main application markup, styles, and React app
├── react.production.min.js       # Bundled React 18 production build
├── react-dom.production.min.js   # Bundled ReactDOM 18 production build
├── favicon.svg                   # Site favicon
├── server.py                     # Local Python HTTP server (port 3000)
├── start.bat                     # Windows launcher script
├── screenshots/                  # Desktop (1440x900) site screenshots
│   ├── cover-overlay.png
│   ├── hero-invitation.png
│   └── celebrations-venues.png
└── README.md
```

## Run Locally

```bash
# Using the included server script (serves on http://localhost:3000)
python server.py

# Or serve on a custom port (e.g., 3300)
python -m http.server 3300
```
