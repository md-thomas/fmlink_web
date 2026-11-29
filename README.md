# fmlink_web has moved

**This repo is archived.** The FMlink web interface now lives in the
[fmlink](https://github.com/md-thomas/fmlink) repo, in its
[`web/`](https://github.com/md-thomas/fmlink/tree/main/web) folder, with
this repo's full history (moved 2026-11-29).

To set up a station, follow fmlink's
[GettingStarted.md](https://github.com/md-thomas/fmlink/blob/main/GettingStarted.md).
You need two checkouts now, `fmlink` and `ota_sim`:

```bash
git clone https://github.com/md-thomas/fmlink.git
git clone https://github.com/md-thomas/ota_sim.git
```

Already running a station from a `fmlink_web` checkout? Copy its
`station.env` and `settings.json` into `fmlink/web/`, set up the venv
there (GettingStarted.md step 3), and re-run `fmlink/web/install.sh` to
point the systemd service at the new folder.
