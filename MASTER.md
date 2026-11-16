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
- **Commerce:** negotiation in chat with locked agreed prices, Buy Now,
  split payments (shop + worker).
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
   suspension silently did nothing for months. Pattern is now
   `_ensure_suspension_column()`: `PRAGMA table_info` then `ALTER TABLE`, once,
   idempotent, safe on a fresh database and on the live one.
10. **The analyze gate is `flutter analyze --no-fatal-infos`.** Plain
    `flutter analyze` exits 1 on ~130 pre-existing info lints with zero errors
    and zero warnings; `flutter build web` is still the real compile gate.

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
4. **Bump the version** (`pubspec.yaml` + `appVersion` in `main.dart`), rebuild
   the APK, copy to `NaYouGet.apk`, publish the release with `--latest`.
5. Restart the Pi service to refresh the version cache if you want `/version`
   to update immediately:
   `kill $(systemctl show nayoutget.service -p MainPID --value)`, wait 15 s.
6. **Sync the backend** from the Pi to the private repo.

---

## 6. CURRENT STATE (2026-11-16)

```
app        82fe925   privacy-gate refusal in chat (web only so far)
backend    09f2a7f   messaging privacy gate, real is_suspended column
APK        v1.0.8    published 12 Nov
GitHub     v1.0.8    Latest
```

The gate is **live on the Pi** (deployed 16 Nov, verified from the Tailscale
URL: stranger `403`, shop owner `200`). Both repos are one commit ahead of
GitHub until the pushes land.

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

---

## 8. THE NEXT PHASE

- **BACKUPS — top priority and now the blocker for everything else.**
  Nothing backs up `/home/random/sierra_leone_app.db` or
  `/home/random/private/kyc/`. One dead SD card and every real user, order and
  KYC photo is gone. Spec and the exact agent brief: `BACKUP_BRIEF.md`.
  Security Agent owns it. A copy that stays on the same SD card is not a
  backup — off-device is part of "done". **No WAL switch until a verified
  snapshot exists.**
- **Backend hardening (P2).** Missing live indexes (messages, merchants,
  appointments, shipments, employees, plus `orders.customer_id` /
  `orders.driver_id` for the gate's cost), WAL mode, and the stale `/version`
  fallback (`1.0.5`; 1.0.8 shipped). One deploy, after the backups exist.
- **The walkthrough (oldest outstanding item).** A full end-to-end test on a
  real phone. Two things have **never** run on hardware:
  **zoom at 1.5×** and the **KYC photo picker**.
- **Hawa's onboarding.** Give Hawa control of her account and teach her the app.
- **Mbalu's December trip.** Onboarding toolkit: QR codes, admin-created shops.
- **Cut v1.0.9** once the walkthrough fixes are known, so the release carries
  confirmed fixes rather than another untested feature.
- **Future:** police database, medical records system.
