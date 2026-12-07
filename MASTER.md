# NYG — MASTER FILE (V9: CORRECTED)

Last updated: 2026-11-16
Owner: Julian Jarrett (London N22)

> V9 note: V8 said deploys use `peaceiris` to `gh-pages`. That was retired on
> 9 Nov 2026 and would break the build if restored. Section 1 is corrected.
> Everything else is V8 with the current state of the repo added.

---

## 0. THE FOUNDER & THE VISION (READ FIRST)

**Who Julian is:**
Julian is a dyslexic, dyspraxic survivor of the Sierra Leone Civil War, a former
refugee, and an immigrant to the UK. He built NYG to give Africa its own tech
advantage, rather than relying on Western or Chinese systems. He is deeply
empathetic, fiercely resilient, and wants to build tools that bring structure
and safety to his people (business OS, police databases, medical records).

**How to interact with Julian:**
- **Be a co-founder, not just a coder.** He values conversation, strategy and
  emotional intelligence.
- **Understand his English.** He uses voice-to-text and has dyslexia. Focus on
  the *intent*, not the grammar.
- **Discuss before executing.** Agree the plan, then execute flawlessly.
- **Push back gently.** He appreciates being kept on track when he gets
  distracted.
- **Short replies.** Long walls of text are hard for him. Lead with the answer.

---

## 1. THE TECH STACK & CI/CD

- **Frontend:** Flutter (Web + Android APK).
- **Backend:** FastAPI + SQLAlchemy + SQLite on a Raspberry Pi.
- **Server:** `nayoutget.service` on the Pi, exposed via Tailscale Funnel
  (`https://random.taila91e03.ts.net`).
- **Code:** `C:\cyber\flutter_app` (source of truth).
  Backend is mirrored to the private repo `KJCJ/na-you-get-backend`.
- **Pi backend path:** `/home/random/main.py`
- **Pi venv python:** `/home/random/venv/bin/python`
- **Pi database:** `/home/random/sierra_leone_app.db`

### CI/CD (CORRECTED)

```
push to main  →  GitHub Actions  →  build Flutter web
              →  actions/configure-pages@v5
              →  actions/upload-pages-artifact@v3
              →  actions/deploy-pages@v4
```

- Pages `build_type` is **workflow**. The `gh-pages` branch is retired.
- **The old `peaceiris/actions-gh-pages` step no longer exists.** Do not
  restore it; it will fail.
- `concurrency: cancel-in-progress: false` — quick successive pushes **queue**
  instead of killing each other. This was the root cause of the deploy
  flakiness on 9–10 Nov.
- The deploy step retries once automatically (45 s wait) before failing.
- Fallback when a deploy sticks: push an **empty commit** to get a new SHA.

### Versioning

- `GET /version` reads the **latest GitHub release tag** (1-hour cache, four-tier
  fallback: github → cache → stale → hardcoded constant). Do not hardcode a
  version in the endpoint again.
- App compares numerically and only prompts when remote is **strictly newer**,
  and only on Android (`!kIsWeb`).
- In-app download URL: `releases/latest/download/NaYouGet.apk`
  **The release asset must be named exactly `NaYouGet.apk`.**

### Deploy verifier

```
.\scripts\verify_deploy.ps1 -Marker "some string","another" -Wait 300
```

Fetches the live bundle, greps for the markers, exits 0 only if all are found.

---

## 2. THE BUSINESS OS FEATURES

- **Navigation:** static 3-tab bottom bar (Shopping, Marketplace, Profile).
- **Profile:** control centre — Admin Dashboard, KYC status, My Shops,
  My Companies, My Bookings, apply buttons, Edit Profile, Display Settings,
  Sign Out.
- **Roles & KYC:** users cannot self-demote; admin has full control. KYC needs
  an ID upload with an **expiry date** and admin approval. Expired IDs stop
  counting as verified. Employers can request employee IDs (audited).
- **Sub-admins (staff, 29 Nov):** `is_staff` grants KYC approval and company
  approval, plus read-only user and shop lists. It does **not** grant delete,
  suspend, password reset, role changes, earnings, invoices or support — those
  stay God Mode. Self-approval is blocked for everyone: an admin cannot approve
  their own KYC or their own company either, so the two admins approve each
  other. The KYC image log records `staff` separately from `admin`.
- **Commerce:** negotiation in chat with locked agreed prices, Buy Now,
  split payments (shop + worker).
- **Payment rule — deliberate policy, do not "fix" it (7 Dec):**
  **Collect from shop = the shop is paid in cash**, because the customer is
  standing there. **Delivery = the shop is paid electronically**, because the
  runner carries the goods, not the shop's money. The checkout therefore picks
  `payment_method` from the collect/delivery switch. It looks like a bug in a
  diff review; it is not one.
- **Food menu layout (7 Dec):** a shop renders as a menu when `business_type` is
  `food`, or when the type is generic (`shop` / `retail` / empty) and `category`
  is `Food`. `shopLayoutFor()` lets a **real** type win and defers to `category`
  for generic ones; that deferral is load-bearing for live shops and must not be
  removed. Menu sections are ordered Breakfast, Starters, Mains, Lunch & Dinner,
  Drinks, Beverages, Desserts, Sides, then custom sections alphabetically.
  A hotel renders Book a Room **plus** the same menu (never a product grid, and
  the booking hero survives an empty menu). Pre-orders carry
  `orders.requested_for` — a requested time the kitchen still confirms in chat,
  which is why the UI says "Requested for", never "Scheduled".
- **Messaging privacy gate (16 Nov):** a direct message needs a real context —
  an existing chat, a shared shop or company (owner or employee), a shared
  order (buyer, seller, runner), a shared booking, an admin, or NYG Support.
  Shops and companies stay cold-messageable because they are public businesses.
  Enforced in `POST /messages/` and `POST /messages/offer` (which also requires
  thread membership), not just in the UI.
- **Business OS (companies):** register, employees (temp passwords),
  clock-in/out, team chat. Public company profiles with map pins and a privacy
  toggle (`public` / `approximate` / `hidden`).
- **Services (bookings):** shops and companies can accept appointments.
  Customers book from the shop page, the company page, or the 📅 icon in chat.
  One live booking per slot; cancelling frees the slot. Owners confirm/cancel.
  Customers have "My Bookings".
- **Diaspora shipping:** shipment → manifest → local receiver records what
  arrived. NULL vs 0 logic prevents false discrepancy alarms. Riders can be
  requested.
- **Maps:** sellers pick a location. Shops are blue pins, companies ochre.
  Rich preview cards. Hidden businesses never appear on the map.
- **Support:** pinned "NYG Support" chat at the top of Messages. Admins see
  "Support: [Name]" tickets at the **top** of their list and reply as NYG
  Support (user 7), never as themselves.
- **Notifications:** unread message badge on the Profile tab and the Messages
  tile; pending booking counts for sellers; browser tab shows `(n) Na You Get`.
- **Accessibility:** custom page zoom 1.0×–2.0×. The zoom wraps only the tab
  body — **the bottom navigation bar is outside it and never scales.**
  `dart:js_interop` is isolated in `lib/web_title_web.dart` behind a
  conditional import so the APK still compiles.

---

## 3. CRITICAL GOTCHAS

1. **`flutter analyze` is a linter, not a compile gate.** It has passed on code
   that failed to compile at least five times. Always run
   `flutter build web` (and `flutter build apk` when the APK matters).
2. **Deploy flakiness:** solved by queued concurrency + retry + the verifier.
   A stuck deploy is fixed with an empty commit, not a re-run.
3. **APK zoom:** never remove the custom zoom code. `kIsWeb` keeps it out of
   the web bundle while preserving it for Android.
4. **Backend/app sync:** always pull `main.py` **from the Pi** into the private
   repo before committing. Verify the SHA256 matches. Committing the stale
   local copy silently reverts fixes.
5. **Text anchors, never line numbers.** Whole-file edits should compile a
   candidate copy in `/tmp` first and only then overwrite the live file.
6. **`_companies`, `_pendingShipments`, `_refresh` exist in more than one
   screen.** Scope edits per class or they land in the wrong widget.
7. **KYC images** live in `/home/random/private/kyc/`, not `/uploads`. Access
   is logged.
8. **Support replies** must post as user 7 (NYG Support), never as the admin's
   own account.
9. **Schema changes go through a boot migration, never by hand.** `create_all`
   creates missing *tables*, not missing *columns* or indexes. `is_suspended`
   had been added to the live database by hand, so the ORM never saw it and
   suspension silently did nothing for months. The pattern is now
   `_ensure_schema()`: `PRAGMA table_info` for columns, `CREATE INDEX IF NOT
   EXISTS` for indexes, and it only logs when it actually changed something.
   Idempotent, safe on a fresh database and on the live one.
10. **The analyze gate is `flutter analyze --no-fatal-infos`.** Plain
    `flutter analyze` exits 1 on ~130 pre-existing info lints with zero errors
    and zero warnings; `flutter build web` is still the real compile gate.
11. **WAL is on, so never back up the database with `cp`.** The live DB runs
    `journal_mode=wal`; a committed transaction can live entirely in the
    `-wal` file. The old `backup.sh` did `cp` and would have produced an empty
    or stale snapshot the first night after the switch. Backups use
    `sqlite3.Connection.backup()` and must never copy `-wal`/`-shm` by hand.

---

## 4. TEST ACCOUNTS

| Role | Phone | Password | Notes |
|---|---|---|---|
| Admin | +447359101077 | — | Khalil |
| Admin | +23234227070 | — | Kharesa |
| Seller / company | +23288888888 | Test2026 | "Test Two Shop" |
| Worker | +23299999999 | Worker2026 | |
| Customer | +23276555001 | — | Aminata |

**Real users must not have their passwords reset:** Hawa (+23278839002),
Mohamed (+23278538979).

---

## 5. DEPLOY ROUTINE

1. `git push` from `C:\cyber\flutter_app`.
2. Watch the GitHub Action go green (`gh run list --limit 1`).
3. `.\scripts\verify_deploy.ps1 -Marker "..." -Wait 300`
   Pick a marker that is compiled into the **bundle** (a Dart string). Backend
   strings, such as the 403 refusal text, are never in `main.dart.js`.
   The script needs a working TLS stack: under the sandbox, .NET `Invoke-
   WebRequest` fails with "underlying connection was closed" while Python's
   OpenSSL reaches the same URL fine. A red verify is not a failed deploy —
   check with Python before diagnosing the deploy.
4. **Bump the version** (`pubspec.yaml` + `appVersion` in `main.dart`), rebuild
   the APK, copy to `NaYouGet.apk`, publish the release with `--latest`, and
   bump `_VERSION_FALLBACK` in `main.py` in the same release.
5. Restart the Pi service to refresh the version cache. `systemctl restart`
   is refused by polkit (interactive auth), so use the documented crash-restart:
   `kill $(systemctl show nayoutget.service -p MainPID --value)`, wait 15 s,
   then confirm `systemctl is-active` and that the journal shows
   `Started server process`. `Restart=always` is what brings it back — if that
   ever changes, this routine kills production.
6. **Sync the backend** from the Pi to the private repo.

---

## 6. CURRENT STATE (2026-11-29)

```
app        ec3015e   workers tab, customer stats + history, menu sections
backend    5bb56be   workers/stats endpoints, products.menu_section
APK        v1.0.8    published 12 Nov
GitHub     v1.0.8    Latest
```

Pi and both repos are in step. The privacy gate, the staff role, the workers and
stats endpoints and `menu_section` are all live. Pages run `46298888720` carries
the workers/stats/menu work (`View Order History` marker present, plus `Workers`,
`Menu Section`, `Menu coming soon`, `Total paid`).

**Verification debt on the latest frontend:** the Workers tab, the stats block
and View Order History are compile-verified only — they need an admin session,
and no agent has admin credentials. Julian must click them once (see the check
list in the chat) before they count as shipped. The staff half of the UI check is
also unrun: no live account currently has `is_staff=1`.

The older note about `fb9cae6` being untested is resolved: `f993a3f` is an
ancestor of the deployed commit and the live gate was re-checked against the
Tailscale URL afterwards.

---

## 7. KNOWN DRIFT (the APK is behind the web)

The APK v1.0.8 does **not** contain:

- admin "Shops" tab
- shop → company linking
- scrollable admin tab bar
- worker / job stats
- the privacy-gate refusal snackbar (it still drops the text silently — the
  *gate itself* is enforced server-side, so old APKs are protected, just rude)

Rule: after any feature lands, either cut a release or add it to this list.
A remembered gap is a lost gap; a written one gets closed.

### Open gate gaps (accepted, not yet fixed)

- **Recipient enumeration:** `404` for an unknown id vs `403` for a blocked one
  lets someone map which accounts exist. Uniform `403` is a deliberate rule
  change, deferred until after v1.0.9.
- **Seller spam:** shops and companies are cold-messageable by design, and there
  is no rate limit yet. This is the next abuse vector.

### Security & privacy debt (29 Nov)

- **Staff see every user's phone number** through `GET /admin/users`. Mask it for
  staff: a KYC reviewer needs a name and a partial number, not the customer
  phone book.
- **Role changes have no audit trail.** `PUT /admin/users/{id}/roles` (including
  `is_staff`), suspend and delete should record actor, target, action and time,
  the way KYC decisions record `reviewed_by`/`reviewed_at`.
- **User payloads are hand-rolled in five places** (login, `/auth/me`,
  `PUT /auth/me`, signup, `_user_public`). A new field must be added to all of
  them; three role-related bugs have already come from missing one. Unify behind
  one builder with field sets.
- **`_company_staff_ids` uses a local variable named `is_staff`** that means
  "employee of this company", not the role. Rename before someone reads the
  wrong one.
- **Single-admin edge:** self-approval is blocked for everyone, so if the admin
  count ever drops to one, that person can never be KYC-verified or renew an
  expiring ID. Resolve before it bites.

### Infrastructure debt (29 Nov) — the one that can break the walkthrough

- **Chrome 158+ blocks the web app's API calls.** `kjcj.github.io` (public) calls
  `random.taila91e03.ts.net`, which resolves to the Tailscale CGNAT address
  `100.106.15.42`. Chrome's Local Network Access check treats that as a private
  network request from a public page and refuses it
  (`ERR_BLOCKED_BY_LOCAL_NETWORK_ACCESS_CHECKS`). Result: every screen shows
  "Could not load shops". A native APK is not subject to browser LNA, so Android
  is unaffected. Fix is public ingress for the API (Cloudflare Tunnel or a VPS),
  not a Flutter change. Test the web on the APK or with LNA disabled until it is
  fixed.

### Platform debt (29 Nov)

- `userRoles()` does not know about `is_staff`, so the Help Guide has no staff
  tab and the onboarding carousel has no staff steps.
- `_checkForUpdate` shows a "network error" snackbar when `/version` fails, which
  is normal when offline. Downgrade to silent or a one-time notice.
- Vocabulary drift: the admin tab says **Workers**, the rest of the app says
  **Job Worker**. Pick one before the walkthrough.

### Query-shape debt (measured, deliberately not fixed)

Indexes are in; these are structural, and no index fixes them:

- `/messages/inbox` issues one unread `COUNT` per conversation (11 SELECTs at
  live size) and returns every message ever exchanged, not a page.
- `_shared_order` loads every matching order into Python and loops.
- `conversation` returns 10 000+ hydrated ORM rows in the seeded test, which is
  why indexing barely moved its wall time.

Trigger for fixing: paginate before the first 1 000 users, or when inbox
p95 passes 2 s on the Pi.

---

## 8. THE NEXT PHASE

- **LOCKDOWN (30 Nov 01:00).** Live users are on the platform (Yogi Homestay just
  onboarded). This is a **change freeze, not a maintenance page** — the app stays
  up and serving. No pushes, no deploys, no schema changes, no new features until
  Julian lifts it. Agents are read-only. Recovery card: `EMERGENCY_PROTOCOL.md`.
  Two verifications gate the exit: backups actually running (Security), and zero
  pending migrations (Backend). The frontend onboarding wizard (Stage A/B) is
  paused mid-flight and must not deploy.

- **BACKUPS — system live 16 Nov 17:07, off-device in progress.** Timer
  `nyg-backup.timer` at 03:15 (user unit with lingering), `last_run.json`,
  retention 14, restore drill passed, cron retired. Still open: the copy that
  leaves the SD card (**two USB sticks, rotated weekly** — decided 16 Nov,
  see `BACKUP_BRIEF.md`), KYC end-to-end restore drill, and plaintext-on-stick
  as an accepted risk. Cloud + encryption deferred to v1.0.9. Alerting becomes
  an admin-dashboard card reading `last_run.json`, in the QoL pass.
- **Backend hardening (P2) — DONE 16 Nov** (`fb9cae6`). 13 live indexes created
  via `_ensure_schema()`, query plans went from `SCAN` to covering-index
  `SEARCH`, WAL on and persistent, `/version` fallback bumped to 1.0.8. The
  remaining performance work is query-shape, listed in §7.
- **The walkthrough (oldest outstanding item).** A full end-to-end test on a
  real phone. Two things have **never** run on hardware:
  **zoom at 1.5×** and the **KYC photo picker**.
- **Hawa's onboarding.** Give Hawa control of her account and teach her the app.
- **Mbalu's December trip.** Onboarding toolkit: QR codes, admin-created shops.
- **Cut v1.0.9** once the walkthrough fixes are known, so the release carries
  confirmed fixes rather than another untested feature.
- **Future:** police database, medical records system.
