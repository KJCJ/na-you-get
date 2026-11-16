# NYG — Backup Brief (top priority, 16 Nov 2026)

Owner: NYG - Security & KYC
Context: there is **no** verified backup system for the live database or the KYC
folder. If the Pi's SD card fails, every real user, order, booking and KYC photo
is lost, permanently.

Status at 16 Nov 17:00 (read this before trusting the section below):

- A nightly cron job exists: `0 3 * * * /home/random/backup.sh`. It has no
  timer, no `last_run.json`, no retention, no off-device copy, no restore check,
  and the script lives only on the Pi — untracked in git.
- That script used `cp` until this afternoon. Under WAL (now on) that produced
  an empty snapshot. It has been rewritten to use `Connection.backup()` and an
  `integrity_check`, and one run under WAL passed. That is one run, not a system.
- Baseline snapshot taken by the Backend agent:
  `/home/random/backups/manual-2026-11-16T16-50-11Z/`, integrity ok.

Give the agent exactly the prompt below. It is written to be pasted whole.

---

You are **NYG - Security & KYC**. Build the backup system for the Raspberry Pi
that runs the NYG backend. One dead SD card and every real user, order and KYC
photo is gone. This is the highest priority on the board, above the walkthrough.

Read `MASTER.md` first. Verify each fact below on the Pi before you rely on it
(`ls -ld`, `systemctl cat nayoutget.service`, `crontab -l -u random`) and correct
me in your report if any of it is wrong.

**Known facts**
- Service: `nayoutget.service`, runs as user `random`.
- Live DB: `/home/random/sierra_leone_app.db`, **WAL mode is on** since
  16 Nov 17:00. Committed data can live entirely in the `-wal` file, so `cp` of
  the `.db` alone is not a backup. Only `sqlite3.Connection.backup()` is safe;
  never copy `-wal`/`-shm` by hand.
- Existing backup script: `/home/random/backup.sh`, run by cron at 03:00, fixed
  today to use `Connection.backup()`. It is not in git, has no monitoring and no
  retention.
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
   `IOSchedulingClass=idle`, logs to journald. **Remove the 03:00 cron line in
   the same change** — two schedulers fighting over the same directory and
   retention policy is how a good snapshot gets pruned by a stale one.
   The script itself must be committed (`backend/deploy/backup.sh`, or the
   Python you write if you replace it): the Pi copy is a deploy target, not the
   source of truth. Today the only copy of `backup.sh` is the one that dies with
   the SD card.

4. Off-device copy — **decided 16 Nov: two USB sticks, rotated weekly.**
   Cloud is deferred until v1.0.9; there is no SSH server and no rsync target
   on Julian's PC, and we are not adding a paid service today.

   - **Stick A** stays plugged into the Pi. Every run mirrors the newest
     snapshots onto it and verifies each file's sha256 against the manifest.
   - **Stick B** lives away from the Pi. Swap A and B weekly; the swap is
     manual, documented, and logged.
   - Format: ext4, label `NYG_BACKUP`, mounted at `/mnt/nyg-backup` by UUID in
     `/etc/fstab` with `nofail` and `x-systemd.device-timeout=10s`, so a
     missing stick never blocks boot. Directory mode 700, owned by `random`.
   - **A missing or unwritable stick is a failure, not a skip:** exit non-zero,
     keep the local snapshot, record `offsite=error` in `last_run.json`, let the
     unit go red. Never write "offsite" data to a path on the SD card.
   - Encryption: plaintext on these two sticks is an **accepted risk** while the
     user base is this small, because a lost passphrase is a worse failure than
     a lost stick. Revisit before the cloud step and before IDs pass a few
     dozen. Written down, not forgotten.
   - The restore drill must read the DB and one KYC image **from the stick**,
     not from the Pi's copy. A copy nobody has read back is a hypothesis.

   If `sudo` on the Pi is interactive (it was for `systemctl restart`), prepare
   the exact commands, stop, and hand them over — do not fake the mount, and do
   not leave the stick half-set-up.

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
