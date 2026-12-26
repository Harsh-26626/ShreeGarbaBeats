# Shree Garba Beats — Frontend

Static multi-page web application for **Shree Garba Beats: The Grand Garba Night**, an annual Navratri Garba & Dandiya event hosted at Ashoka Hall School, Vijay Nagar, Jabalpur.

Live domain: [`shreegarbabeats.online`](https://shreegarbabeats.online)  
Backend API: `https://shreegarbabeatsbackend.onrender.com`

---

## Features

### Public Landing Page (`index.html`)
- **Animated hero section** powered by GSAP & ScrollTrigger (rotating concentric Garba ring, crossing dandiya sticks with spark burst, character-by-character title reveal, and subtle grain texture).
- **Reduced-motion support** via `prefers-reduced-motion` media queries and GSAP fallback handling.
- **Session-aware navigation**: automatically switches the header CTA from `Register Now →` to `View Details →` (`success.html`) when a `user` record exists in `localStorage`.
- **Event & schedule information**: dates (`14th & 15th October 2026`), venue, free Garba workshop (`1st October`), daily practice sessions (`From 2nd October, 3:00 PM – 6:00 PM`), entry ticket card (`₹300` DJ Night & Freestyle), main sponsor (`Shri Fitness Gym`), and early registration offer (`20% off` for the first 100 registrations).
- **Direct organizer contacts**: click-to-call `tel:` links for registration and ticket inquiries.
- **Social & venue integration**: Instagram link (`@shreegarbabeats`), embedded Google Maps iframe, and direct Google Maps link.

### Participant Registration (`register.html`)
- Two-column editorial layout with custom inline SVG rangoli pattern, dandiya mark, and animated festive light strip.
- Client-side validation on `blur`, `input`, `change`, and `submit` (name, 10-digit numeric phone number, email, and pass category).
- Submits JSON to the backend, stores the returned user object in `localStorage` under the key `user`, and redirects to `success.html`.
- Includes the pre-event timeline, entry ticket details, sponsor info, and contact directory below the fold.

### Registration Confirmation & UPI Payment (`success.html`)
- Reads participant details from `localStorage` (redirects to `/register.html` if absent).
- Re-syncs the latest participant record and payment status from the backend on load; clears `localStorage` and redirects to `/register.html` if the server returns `404`.
- Dynamically displays either:
  - A **category-specific UPI QR code** when payment is pending, or
  - A **"Payment received ✓"** confirmation block once `is_payment_complete` is `true`.

### Admin Portal (`adminstration/`)
- **Admin Login (`adminstration/login.html`)**: cookie-based authentication (`credentials: 'include'`) using `FormData` with inline loading spinner and error banner feedback.
- **Admin Dashboard (`adminstration/dashboard.html`)**:
  - Protected route — redirects to `login.html` if the dashboard fetch does not return HTTP `200`.
  - Total registration counter badge.
  - Real-time client-side search by participant name with clear button.
  - Loading skeleton shimmer, empty-list state, and empty-search state.
  - **Inline editing** for `name`, `email`, `phone`, `category`, and `is_payment_complete` (`Enter` to save, `Escape` to cancel) with optimistic UI updates and automatic rollback on failure.
  - **Delete confirmation modal** with optimistic removal and automatic rollback on failure.
  - **Register User modal** allowing admins to create registrations on behalf of participants with digits-only phone enforcement and automatic list reload fallback.
  - **Logout** action clearing the server session and redirecting back to the site root.

---

## Registration Categories & QR Assets

| Category Enum | Display Label | Price | UPI QR Asset |
| :--- | :--- | :---: | :--- |
| `GENERAL` | General Entry | ₹300 | `assets/general_entry_qr.png` |
| `STAG` | Stag | ₹600 | `assets/stag_entry_qr.png` |
| `COUPLE` | Couple | ₹1100 | `assets/couple_entry_qr.png` |
| `GROUP_5` | Group of 5 | ₹2500 | `assets/group_5_entry_qr.png` |
| `GROUP_10` | Group of 10 | ₹4500 | `assets/group_10_entry_qr.png` |
| *(default fallback)* | — | — | `assets/gloabl_qr.png` |

---

## Tech Stack

- **Markup & Styling**: Vanilla HTML5, CSS3 (CSS custom properties/design tokens, Grid, Flexbox, `backdrop-filter`).
- **Scripting**: Vanilla ES6+ JavaScript (Fetch API, `localStorage`, `FormData`, DOM APIs).
- **Typography**: Google Fonts — `Cormorant Garamond` (display serif) & `Inter` (body/UI sans-serif).
- **Animation**: [GSAP 3.12.5](https://gsap.com/) + `ScrollTrigger` (via CDN on `index.html`).
- **Graphics & Maps**: Hand-coded inline SVGs (no icon library) and Google Maps Embed `<iframe>`.
- **Hosting & CI**: GitHub Pages with custom domain (`CNAME`) and a Jekyll Docker build workflow (`.github/workflows/jekyll-docker.yml`).
- **No build step / no package manager**: Zero Node.js dependencies or bundler required.

### Design Tokens
All pages share a consistent warm festive palette defined via CSS variables:

| Token | Value | Role |
| :--- | :--- | :--- |
| `--bg` | `#f6efe4` | Sand background |
| `--bg-deep` / `--bg-2` | `#efe0c8` | Deeper cream alternate surface |
| `--ivory` | `#362820` | Primary body text (deep warm brown) |
| `--ivory-dim` | `#8e7c6a` | Secondary / muted text |
| `--gold` | `#b9835b` | Rose-gold hover & decorative accents |
| `--gold-light` | `#7a2331` | Deep wine primary accent / CTAs |

---

## Project Structure

```text
shrigarba_frontend/
├── .github/
│   └── workflows/
│       └── jekyll-docker.yml   # CI build using jekyll/builder:latest on master
├── adminstration/
│   ├── dashboard.html          # Protected admin participant management table
│   └── login.html              # Admin sign-in page
├── assets/
│   ├── couple_entry_qr.png     # Couple pass UPI QR
│   ├── general_entry_qr.png    # General entry UPI QR
│   ├── gloabl_qr.png           # Fallback default UPI QR
│   ├── group_5_entry_qr.png    # Group of 5 UPI QR
│   ├── group_10_entry_qr.png   # Group of 10 UPI QR
│   └── stag_entry_qr.png       # Stag pass UPI QR
├── CNAME                       # Custom domain (shreegarbabeats.online)
├── index.html                  # Public landing page
├── register.html               # Public registration form & event info
└── success.html                # Confirmation & UPI payment QR page
```

---

## API Endpoints

Base URL: `https://shreegarbabeatsbackend.onrender.com`

### Public / Participant Endpoints

| Method | Endpoint | Content-Type / Auth | Purpose | Request / Query | Response |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/users/register` | `application/json` | Register a new participant | `{ name, phone, email, category }` | `200` with created user JSON |
| `GET` | `/users/fetch` | None | Fetch latest participant details & payment status | `?phone=<phone>` (plus `&user=<userId>` if defined) | `200` with user JSON, or `404` if not found |

### Admin Endpoints

All protected admin endpoints send `credentials: 'include'` to attach session cookies.

| Method | Endpoint | Content-Type / Auth | Purpose | Request Body | Response |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/adminstration/login` | `multipart/form-data` (`FormData`), `credentials: 'include'` | Sign in as admin | `admin`, `password` | `200` sets session cookie |
| `GET` | `/adminstration/dashboard` | `credentials: 'include'` | Fetch all registered participants | — | `200` with JSON array of user objects |
| `POST` | `/adminstration/logout` | `credentials: 'include'` | End admin session | — | Redirects to `../` on client |
| `PUT` | `/users/edit` | `application/json`, `credentials: 'include'` | Update participant fields & payment status | Full user object (`userId`, `name`, `email`, `phone`, `category`, `is_payment_complete`) | `2xx` on success (rolls back UI otherwise) |
| `DELETE` | `/users/delete/{userId}` | `credentials: 'include'` | Delete a participant registration | Path parameter `userId` | `2xx` on success (rolls back UI otherwise) |

### Expected User Object Shape

```json
{
  "userId": "string | number",
  "name": "John Doe",
  "email": "john@gmail.com",
  "phone": "8080555555",
  "category": "GENERAL | STAG | COUPLE | GROUP_5 | GROUP_10",
  "is_payment_complete": false
}
```

---

## Local Setup

Because there is no build pipeline, you only need a static HTTP server. Avoid opening HTML files directly via `file://` because `success.html` uses root-relative paths (`/assets/...` and `/register.html`).

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd shrigarba_frontend
   ```

2. **Serve locally** using any static server of your choice:
   ```bash
   # Using Python 3
   python -m http.server 8080

   # Or using Node.js (serve)
   npx serve .
   ```
   *(Alternatively, use the VS Code Live Server extension.)*

3. **Open in browser**
   - Landing page: `http://localhost:8080/`
   - Registration: `http://localhost:8080/register.html`
   - Confirmation: `http://localhost:8080/success.html`
   - Admin login: `http://localhost:8080/adminstration/login.html`

> **Note on Admin Auth Locally:** Admin API calls use cookie-based authentication (`credentials: 'include'`) against the remote Render backend. Cross-origin browser cookie restrictions (`SameSite` / `Secure` / CORS allow-origins) may block admin login or dashboard fetches when running on `http://localhost`.

---

## Deployment

- The site is configured for **GitHub Pages** with the custom domain defined in `CNAME` (`shreegarbabeats.online`).
- `.github/workflows/jekyll-docker.yml` runs on pushes and pull requests to `master`, building the site inside the `jekyll/builder:latest` Docker container (`jekyll build --future`).

---

## Notes & Known Quirks

- **Exact spelling**: Both the folder name and backend API prefix use `adminstration` (without the second `i`), and the fallback QR image is named `assets/gloabl_qr.png`. Do not rename these without updating every matching reference (and the backend routes).
- **Client-side user state**: `index.html` and `success.html` read `localStorage.getItem('user')`. Clear this key in DevTools if you want to reset the registration flow in the browser.
- **Public registration error handling**: `register.html` only handles `res.status == 200`; failed responses or network errors leave the button in its disabled `Registering…` state.
- **Pointing to a different backend**: The API base URL (`https://shreegarbabeatsbackend.onrender.com`) is currently hardcoded across `register.html`, `success.html`, `adminstration/login.html`, and `adminstration/dashboard.html`. Update all four files if deploying against a different environment.
