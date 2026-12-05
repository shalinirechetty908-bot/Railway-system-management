#  RailConnect — Railway Management System

A responsive, single-page **Railway Ticket Booking & Management System** web application inspired by Indian Railways (IRCTC), built with vanilla HTML, CSS, and JavaScript.

## Features

* **Authentication & Profile:** Simulated login (with demo credentials), registration form, and editable user profile.
* **Train Search & Filtering:** Search between stations, select journey date, travel class (`1A`, `2A`, `3A`, `SL`, `CC`, `EC`), and quota, and filter results by departure window or AC availability.
* **4-Step Booking Flow:**
  1. **Passengers:** Add up to 6 passengers with age, gender, and berth preference, plus contact info and live fare/GST calculation.
  2. **Review:** Verify journey details, passenger list, total fare, and terms acceptance.
  3. **Payment:** Simulated UPI (with quick-fill apps & verification), Card, Net Banking, Wallets, and EMI options.
  4. **Confirmation:** Instant 10-digit PNR generation, ticket summary, print support (`window.print()`), and e-ticket actions.
* **My Bookings & PNR Lookup:** View booked tickets, check PNR status, view simulated live status, and cancel tickets.

## Tech Stack

* **HTML5** (single-file application structure)
* **CSS3** (CSS variables, Flexbox, Grid, responsive media queries)
* **Vanilla JavaScript (ES6+)** (in-memory state, DOM rendering, simulated workflows)
* **Google Fonts** (`Rajdhani` and `Inter`)

## Getting Started

No build step or backend server is required to run the prototype:

1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/railconnect-railway-management.git
   cd railconnect-railway-management
   ```
2. Open `index.html` directly in any modern web browser (or serve it with a local static server such as VS Code Live Server).

### Demo Credentials

* **Username:** `demo`
* **Password:** `demo123`

> **Note:** Train schedules, seat availability, PNR records, and payments are simulated in client-side memory for demonstration purposes.

## License

This project is open-source and available under the [MIT License](LICENSE).# Railway-system-management
