# NYG — Backup Brief (top priority, 16 Nov 2026)

Owner: NYG - Security & KYC
Context: there is **no** automated backup of the live database or the KYC
folder. If the Pi's SD card fails, every real user, order, booking and KYC
photo is lost, permanently.

Give the agent exactly the prompt below. It is written to be pasted whole.

---

You are **NYG - Security & KYC**. Build the backup system for the Raspberry Pi
that runs the NYG backend. Nothing is backed up today: one dead SD card and
every real user, order and KYC photo is gone. This is now the highest priority
on the board, above the walkthrough.

Read `MASTER.md` first. Verify each fact below on the Pi before you rely on it
(`ls -ld`, `systemctl cat nayoutget.service`, `sqlite3 --version`) and correct
me in your report if any of it is wrong.

**Known facts**
- Service: `nayoutget.service`, runs as user `random`.
- Live DB: `/home/random/sierra_leone_app.db` (SQLite, default rollback
  journal — not WAL).
- KYC files: `/home/random/private/kyc/`, flat `.jpg` files. These are ID
  photos: never in git, never under `/uploads`, never web-served.
- Backend source on the Pi: `/home/random/main.py`, mirrored to the private
  repo `KJCJ/na-you-get-backend` (`backend/` in this workspace).
- Pi python: `/home/random/venv/bin/python` (system `python3` is fine if the
  script is standard library only, which it must be).

**Deliver these files**

1. `backend/backup_nyg.py` — Python 3, **standard library only** (no pip
   installs on the Pi). It must:
   - a. Use `BACKUP_DIR`, default `/home/random/backups`; create it mode 700.
   - b. Take a consistent copy of the live DB **while the service keeps
     running**, with `sqlite3.Connection.backup()`. Not `cp`, not `.dump`.
     Then open the copy and require `PRAGMA integrity_check` to return `ok`;
     fail loudly if it does not.
   - c. Zip `/home/random/private/kyc/` into the same snapshot with `zipfile`,
     keeping relative paths. Skip a missing or unreadable file with a warning
     rather than aborting the whole run, but never follow a symlink out of that
     folder.
   - d. Write one timestamped snapshot directory per run:
     `/home/random/backups/2026-11-16_031500/` containing:
     - `sierra_leone_app.db`
     - `kyc.zip`
     - `manifest.json` — UTC time, byte size and sha256 of each artefact, the
       row count of `users` and `orders`, and the number of KYC files zipped.
   - e. Set the snapshot directory to 700 and every file to 600. Nothing in
     the backup tree may be world-readable — this snapshot is a copy of every
     ID in the country.
   - f. Prune: keep the newest 14 snapshots and delete older ones **only after**
     the new snapshot has passed verification. Never prune on a failed run.
   - g. Log one summary line to stdout (journald captures it) and write
     `BACKUP_DIR/last_run.json` (UTC time, status, snapshot path, sizes, error
     text if any). Exit non-zero on any failure, so systemd shows the unit as
     failed instead of silently green.
   - h. Support `--dry-run` (report what it would do, touch nothing) and
     `--restore-check <snapshot>` (see 2).

2. Restore check, `--restore-check <snapshot>` — prove the backup is usable:
   copy the snapshot DB to a temp dir, open it, run `integrity_check`, count
   `users` and `orders`, open `kyc.zip` and read one image back fully, then
   delete the temp copy. Never restore over the live DB. This is the check
   cron will never do for us, so it must be one command.

3. `backend/deploy/nyg-backup.service` and `backend/deploy/nyg-backup.timer` —
   a **systemd timer**, not cron: it survives reboots and its failures are
   visible in `systemctl list-timers`. Daily at 03:15,
   `RandomizedDelaySec=600`, `Persistent=true`, `User=random`, `Nice=10`,
   `IOSchedulingClass=idle`, logs to journald.

4. Off-device copy. A backup on the same SD card dies with the SD card, so
   step 3 is not "done" until the snapshot leaves the Pi. Add an rsync step to
   Julian's PC over Tailscale (`rsync -a --delete` to a host read from
   `NYG_BACKUP_REMOTE`; if it is unset, skip with a loud warning and keep the
   local snapshot). Document the one-time SSH key setup in the README. If you
   think a cloud target is the better call, say so in your report before
   building it — do not add a paid service unilaterally.

5. `backend/README.md` — Pi install steps, manual restore procedure
   (`systemctl stop nayoutget`, swap the DB file, permissions, start), what
   retention is, and how to check the system is alive
   (`systemctl list-timers nyg-backup.timer`, `cat last_run.json`).

**Hard rules**
- Never write a snapshot inside `/home/random/uploads`, `/home/random/private`,
  or any directory the web server exposes.
- Never commit a database, a KYC file or a snapshot to git.
- Never `chmod -R` the live folders, never `VACUUM` the live DB, never stop
  the service to take a backup, never delete a snapshot before this run's
  snapshot is verified.
- Test against a **copy** of the DB and a **copy** of the KYC folder before you
  point the script at the live paths.
- If the Pi is unreachable from this machine, write and test everything
  locally against copies, then hand Julian the exact commands to install it.
  Do not claim it is installed when it is not.

**Prove it, then report**
- One real run, with the script's output and the `manifest.json` it produced.
- `--restore-check` on that snapshot, passing.
- `systemctl list-timers nyg-backup.timer` showing the next run, and one
  successful `systemctl start nyg-backup.service` with `journalctl -u` output.
- A real restore drill: start the backend against the snapshot DB in a temp
  dir and confirm `/version` answers and a test login works.
- Honest gaps: off-device copy status, encryption decision, anything you had
  to assume about the Pi.

---

## What "done" looks like

- A timestamped snapshot exists on the Pi, owned by `random`, mode 700/600.
- The timer is enabled and shows a next run.
- A restore from the snapshot has been performed once, by a human, on a copy.
- The newest snapshot exists somewhere that is not the Pi's SD card.
