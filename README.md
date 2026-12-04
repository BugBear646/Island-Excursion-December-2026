# 2M 5L Island Excursion

A private trip site for seven friends travelling to Phuket and Ao Nang, 12–19 December 2026.

**Live site:** https://bugbear646.github.io/Island-Excursion-December-2026/

## What's inside

| Page | Purpose |
|---|---|
| **Home** (`index.html`) | Day-by-day itinerary, an interactive route map that follows the current date, bookings, costs, forex notes and emergency contacts. Booking documents and tickets are locked and open per traveller. |
| **Immigration** (`immigration.html`) | Each traveller's documents and pre-departure checklist, with progress synced across their devices. |
| **Forex** (`forex.html`) | Enter currency exchange bills and invoices, see the true cost of 1 USD and 1 THB after charges, GST and cashback, and convert any amount to INR. |

## How it works

- Static HTML, CSS and JavaScript. No build step and no framework.
- Personal pages unlock with the traveller's passport number. Documents are encrypted in the page and decrypted in the browser, so the passport number is never stored.
- Checklist progress and forex entries are stored in Firebase Realtime Database under hashed keys.
- Email reminders and alerts are sent by a Google Apps Script that is kept private and is not part of this repository.
- Light and dark themes follow the device setting, with a manual toggle.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## License

[MIT](LICENSE) © 2026 Aniket Jha
