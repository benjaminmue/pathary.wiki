# Wiki Changelog

This page tracks major updates to the Pathary Wiki documentation.

---

## 0.7.3 & 0.7.4 - 2026-07-08 - Automated IMDb / Rotten Tomatoes Rating Sync Fixed

### Bug Fixes

- **Scheduled sync now updates IMDb + Rotten Tomatoes ratings.** The nightly `sync:scheduled` cron job (TMDB metadata + OMDb ratings) silently did nothing, so IMDb and Rotten Tomatoes ratings never appeared on movie detail pages. Two stacked bugs in the cron path:
  - **Empty environment (0.7.3).** cron runs jobs with a scrubbed environment, so the container's runtime variables (database credentials, TMDB / OMDb API keys, encryption key) never reached the sync. It fell back to an empty SQLite database and touched no real movies. Fixed by snapshotting the environment at container start and restoring it in the cron job.
  - **Wrong PHP path (0.7.4).** The cron wrapper called `/usr/bin/php`, which only exists in the development image; the production image installs php under `/usr/local/bin/php`, so every run died with exit 127. Fixed by resolving the php binary via `PATH` instead of hardcoding it.
- After the fix, ratings sync automatically every night (movies not updated in 7+ days, up to 1000 per day) and the IMDb / Rotten Tomatoes badges appear alongside TMDB on the movie detail page. Requires the OMDb API key to be configured under `Admin → Server`.

---

## 0.7.2 - 2026-07-07 - Admin Panel Redesign and Security Event Export

### Frontend and UI

- **Redesigned admin panel** — The whole admin area (shell plus all five tabs: Movies, Users, Server, Integrations, Events) now uses the scoped `--pds-*` design tokens with matching light and dark styling. Consistent cards, inputs and buttons across every tab; the tab bar uses short localized labels and an "Admin" header. Modals sit below the fixed navbar and share the same dark, token-based styling. All existing functionality is preserved.
- **Consistent button sizing** — Action buttons across every admin page share one compact size, matching the OAuth buttons on the Server tab.

### Security

- **Export security events** — The `Admin → Events` tab now has an **Export** button. It downloads the currently filtered events (event type, search term and the From / To date range) as a JSON file (`pathary-events-YYYY-MM-DD.json`), returning the full filtered set — capped at 10,000 rows — rather than just the current page. Use it to archive the audit log or hand a scoped time range to an incident review.
- **Event details** — Each event row can be expanded to a details view that includes a read-only raw JSON field for copy/paste. Timestamps are shown as `DD.MM.YYYY HH:MM:SS`.

### Pages Updated

- **Password-Policy-and-Security.md** — Added a "Security Audit Log (Admin)" section documenting the events tab, its filters, the details view and the JSON export endpoint.

---

## 0.7.1 - 2026-07-06 - Movie Detail Redesign, TMDB Facts, FAQ and Unified Search

### Frontend and UI

- **Redesigned movie detail page** — A card-based layout with a hero section (blurred poster backdrop, poster, title, meta line "year · runtime · language · director", genre pills, tagline, overview, popcorn rating, and external rating badges for TMDB, IMDb and Rotten Tomatoes), a TMDB facts grid, a cast carousel, the rating form, and community ratings. Built on scoped `--pds-*` design tokens with matching light and dark styling.
- **Unified search page** — Every query now searches your library and TMDB in one step and shows both sections at once ("Your library" and "From TMDB"), replacing the previous either/or toggle. TMDB results that are already in your library are hidden. Library cards open the movie; TMDB cards offer a "+ Import" action. Uniform cropped poster tiles on a responsive, card-based grid.
- **FAQ page** — New `/faq` page reachable from the site footer. The first entry explains the 1–7 popcorn rating scale (1 Catastrophic … 7 Masterpiece). A "?" help icon next to the community popcorn rating on the movie detail page links straight to `/faq#popcorn`.

### Movies and TMDB

- **New TMDB facts** — Movies now store and display budget, revenue, status and original title. The movie detail page shows a TMDB facts grid that always lists Status, Budget, Revenue, Production and Country (with a "Not available" hint when a value is missing); the original title appears only when it differs from the displayed title. Budget and revenue are shown in millions, and the status is localized. Existing movies pick up the new facts after a re-sync (`php bin/console.php tmdb:movie:sync --hours=0`).

### Pages Updated

- **Frontend-and-UI.md** — Documented the FAQ page, the redesigned movie detail and search pages, and the `--pds-*` token-based redesign approach.
- **Movies-and-TMDB.md** — Documented the four new TMDB fields, the migration, and the re-sync requirement for existing movies.
- **Routing-and-Controllers.md** — Added the `GET /faq` route and `FaqController`, plus the updated search behaviour.
- **Ratings-and-Comments.md** — Cross-referenced the new FAQ popcorn-scale entry.

---

## 2026-07-06 - Mandatory 2FA, Localization and Security Hardening

### Security

- **Mandatory 2FA** — 2FA is now required for every account and can no longer be disabled. Users without 2FA are forced to `Profile → Security` after login until they set it up. The disable endpoints (`POST /profile/security/totp/disable` and the legacy path) return HTTP 403.
- **Re-initialize on a new device** — Users can move 2FA to a new device ("Set up on a new device") by re-entering their current password; the old TOTP configuration is replaced.
- **API 2FA enforcement** — `POST /api/authentication/token` rejects users without 2FA configured (HTTP 403, `TwoFactorSetupRequired`); users with 2FA continue to pass a TOTP or recovery code.
- **Login rate limiting / brute-force protection** — Per client IP: after 10 failed attempts within 15 minutes, further attempts return HTTP 429 for the rest of the window. Persistent (DB-backed `login_attempts` table). Successful logins and `MissingTotpCode` do not count as failures.
- **SMTP password encrypted at rest** — The SMTP password is now stored AES-256-CBC encrypted (same as OAuth secrets) when an encryption key is configured; plain-text fallback otherwise, with existing values encrypted on next save.

### Frontend and UI

- **German/English UI** — The interface is now available in German and English. Language is chosen under `Profile → Profile tab → Language`, stored per user (`user.language`), and persists across sessions and devices. Default is German.
- **Redesigned home page** — New landing page plus an app-wide visual refresh (neutral grayscale, gold accent, Geist font, dark default with light toggle).

### Bug Fixes

- Fixed an issue where incomplete OMDb responses could overwrite stored IMDb / Rotten Tomatoes ratings with NULL.

### Pages Updated

- **Two-Factor-Authentication.md** — Mandatory 2FA, "Set up on a new device", API enforcement, corrected routes table.
- **Authentication-and-Sessions.md** — Mandatory 2FA note, corrected disable route, new login rate-limiting section.
- **Password-Policy-and-Security.md** — Rewrote Failed Login Protection (10/15min per IP, HTTP 429, persistent), added SMTP password encryption note.
- **Frontend-and-UI.md** — Added Language/Localization and Home Page / Design Refresh sections.

---

## 2025-12-22 - Security and UI Update

**Covers main repository commits**: `ca155ec4` through `d8bd95c3` (2025-12-14 to 2025-12-22)

### New Pages Added

- **[Two-Factor Authentication](Two-Factor-Authentication)** - Comprehensive guide to TOTP, recovery codes, and trusted devices
- **[Password Policy and Security](Password-Policy-and-Security)** - Password requirements and security best practices
- **Changelog** (this page) - Track Wiki updates

### Major Updates

#### Security Features

- **Authentication-and-Sessions.md**: Updated 2FA section with recovery codes and trusted device support
- Documented new security routes (`/profile/security/*`)
- Added security audit log functionality
- Updated login flow to include device trust and recovery code options

#### Frontend and UI

- **Frontend-and-UI.md**:
  - Added Footer Navigation section documenting the new sticky footer with GitHub links
  - Expanded Bootstrap Icons section with security and profile page icons
  - Updated Base Layout with flexbox sticky footer pattern and conditional display
  - Added bottom spacing documentation (`pb-4` class)

#### Getting Started

- **Getting-Started.md**:
  - Updated to use `.env.local` for local development (never committed to git)
  - Emphasized port 80 requirement for proper routing
  - Added proper docker-compose command for local development
  - Updated port configuration guidance with `APPLICATION_URL` sync

#### Home Page

- **Home.md**:
  - Added 3 new features to Feature Overview (2FA, Password Policy, Security Audit Log)
  - Reorganized Wiki Navigation with new "Security" section
  - Fixed Wiki link syntax (removed extra `]` brackets)

### Main Repository Changes Documented

#### Security/Authentication (Commits: fd5084e8, 10ee888f, 7d242b3a, 3d08f8fa, d8bd95c3)

- Complete 2FA system with TOTP, QR codes, and authenticator app support
- Recovery codes system (10 single-use backup codes, bcrypt hashed)
- Trusted devices feature (30-day trust via secure cookies, 10 device limit)
- Recovery code confirmation flow with progressive UI
- Password policy enforcement (10+ chars, uppercase, lowercase, number, special char)
- Security audit log for tracking security events
- Security configuration improvements (removed hardcoded credentials)
- Secret scanning documentation and tools

#### UI/UX Improvements (Commits: 2b880b4d, f09647d3, 19c70415, e0c9f94d, e99f38f8)

- Sticky footer navigation with GitHub, Wiki, and Issue links
- Footer hidden on login page
- Consistent bottom spacing across all pages (pb-4)
- Login page centered on all screen sizes
- Bootstrap Icons added to Profile and Security settings
- Improved icon coverage for security features

#### Configuration (Commits: 50aed95c, d8bd95c3)

- `.env.local` approach for local development
- Expanded `.gitignore` patterns for security
- Removed `docker-compose.local.yml` with hardcoded credentials
- Converted `http-client.env.json` to `.example` template

#### Routes (Commit: 3382249e)

- Fixed `/old/*` routes redirect to use correct APPLICATION_URL
- Added 9 new security-related routes for 2FA, recovery codes, and trusted devices

### Files Not Changed (Still Accurate)

The following pages were reviewed and remain accurate:
- Architecture.md
- Database.md
- Deployment.md
- Logging-and-Troubleshooting.md
- Migrations.md
- Movies-and-TMDB.md
- Ratings-and-Comments.md
- Routing-and-Controllers.md

---

## 2025-12-14 - Initial Wiki Creation

**Initial comprehensive documentation** created with the following pages:

- Home.md
- Architecture.md
- Authentication-and-Sessions.md
- Database.md
- Deployment.md
- Frontend-and-UI.md
- Getting-Started.md
- Logging-and-Troubleshooting.md
- Migrations.md
- Movies-and-TMDB.md
- Ratings-and-Comments.md
- Routing-and-Controllers.md

---

[← Back to Wiki Home](Home)
