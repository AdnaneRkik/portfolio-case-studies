# Route & Appointment Map Scheduler

**Web Apps & AI Systems** · Full-Stack Web Developer

> A field team's entire day on one map.

**Outcomes:** Appointments across 6 markets on one map · Geocoding cost cut to near zero · Per-market timezone handling

A multi-market home-services company could not see where its reps were booked or where the gaps were. I built a React and Supabase web app with Google Maps that plots every appointment as a pin, color-coded by day of week, and opens a rep's full daily schedule with gap detection on click. It syncs from Google Sheets, geocodes addresses, dedupes across sources, and handles per-market timezones.

The first version re-geocoded the entire dataset on every load, which ran up a Maps bill fast. I added a persistent geocode cache so each address resolves once and is reused, cutting that cost to near zero while keeping the map instant.

**Stack:** `React` · `Vite` · `Supabase` · `Google Maps` · `Tailwind` · `Vercel`

## Screens

<img src="screens/01-map-overview.png" width="49%" alt="Route & Appointment Map Scheduler screen 1" />
<img src="screens/02-appointment-detail.png" width="49%" alt="Route & Appointment Map Scheduler screen 2" />
<img src="screens/03-data-overview.png" width="49%" alt="Route & Appointment Map Scheduler screen 3" />

---

Interactive case study: https://adnaneautomations.com/#project=route-appointment-map-scheduler

Part of [adnaneautomations.com](https://adnaneautomations.com). Client names and data are anonymized or fabricated for confidentiality. Architecture and results are real.
