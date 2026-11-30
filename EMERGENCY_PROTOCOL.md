# NYG — Emergency Protocol (one page)

**Print this. Keep it on your phone.** Everything here assumes you can SSH to
the Pi over Tailscale as `random`. If you can't, that is its own emergency
(see §5).

Server: `ssh random@100.106.15.42`
App: `nayoutget.service` · local port `8000` · DB `/home/random/sierra_leone_app.db`
Backups: `/home/random/backups` · service code `/home/random/main.py`

---

## 1. The app is down — run these three, in order

```bash
ssh random@100.106.15.42 'systemctl is-active nayoutget.service'
ssh random@100.106.15.42 'kill $(systemctl show nayoutget.service -p MainPID --value)'
sleep 20 && ssh random@100.106.15.42 'curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/version'
```

- **1** prints `active`. If it prints `failed` or nothing, go to §2.
- **2** is a graceful restart. It looks wrong (you are killing the process) but
  `systemd` restarts it automatically — `Restart=always` is what keeps this
  working. `systemctl restart` asks for a password and will refuse.
- **3** must print `200`. Then open the app on your phone and load the shops.

That is the whole recovery for 90% of crashes. It takes about 30 seconds.

## 2. If §1 step 3 did not print 200

```bash
ssh random@100.106.15.42 'sudo systemctl restart nayoutget'
ssh random@100.106.15.42 'journalctl -u nayoutget -n 60 --no-pager'
```

The first asks for your password (that is why it is not in the three). The
second shows the last 60 log lines — the actual error is almost always in there,
and it is what you send me.

## 3. The data looks damaged, not the service

Signs: the app loads but screens say "could not load", or the log says
`database disk image is malformed`, `database is locked`, or `no such column`.

**Never restore over a running service.** Take a snapshot first — the snapshot
is your only way back if the restore goes wrong.

```bash
ssh random@100.106.15.42 'systemctl --user start nyg-backup.service && cat /home/random/backups/last_run.json'
```

Wait for `"status":"ok"`, then:

```bash
ssh random@100.106.15.42 'kill $(systemctl show nayoutget.service -p MainPID --value)'
ssh random@100.106.15.42 'ls -t /home/random/backups | head -5'
```

Pick the newest `auto-*` snapshot directory, then:

```bash
ssh random@100.106.15.42 'cp /home/random/backups/<SNAPSHOT>/sierra_leone_app.db /home/random/sierra_leone_app.db && rm -f /home/random/sierra_leone_app.db-wal /home/random/sierra_leone_app.db-shm && chown random:random /home/random/sierra_leone_app.db && chmod 600 /home/random/sierra_leone_app.db && sudo systemctl start nayoutget'
ssh random@100.106.15.42 'curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/version'
```

**This loses every order and message created after that snapshot.** That is
exactly why §3 starts with a fresh snapshot: if the restore makes things worse,
the pre-restore state still exists on disk.

## 4. What "down" looks like from the outside

The app opens but every screen says "Could not load shops", or login fails with
a network error. Before touching the Pi, open
`https://random.taila91e03.ts.net/version` in a phone browser. If it returns
`{"version": ...}`, the backend is alive and the problem is the app or the phone's
network, not the server.

## 5. Pi will not boot / SD card dead

The Pi needs reflashing and the data comes from a USB stick (stick A, or the
rotated stick B). Follow `BACKUP_BRIEF.md` §"manual restore procedure". Until
that is done, the platform is offline — this is the one scenario where data
loss is real, and it is why the off-device copy matters.

## 6. Never do these

- Never `git pull` on the Pi, or edit `/home/random/main.py` by hand.
- Never `chmod -R`, never `VACUUM` the live database, never delete a backup.
- Never restore a snapshot you have not verified, and never restore while the
  service is running.
- Never reinstall the service "to fix it" before reading the journal.

## 7. Two-minute monthly check

```bash
ssh random@100.106.15.42 'systemctl --user list-timers nyg-backup.timer && cat /home/random/backups/last_run.json'
```

`status: ok`, `integrity: ok`, and a snapshot from the last 26 hours. If the
newest snapshot is older than that, the backup is broken even though the app
looks fine — tell me immediately.
