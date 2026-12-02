# omega-caller-id-updates

Encrypted update files for the Omega Caller ID app on the Omega Dental reception PCs.

- `latest.json` — the current version for each channel (`pilot` = the pilot PC, `stable` = everyone).
- `releases/<version>.bin` — the app's code, encrypted (AES-256-GCM). It can't be read or used without the installed app.

The PCs check this repository every 30 minutes, download a newer version, check it, and install it at a quiet moment (no calls for 5 minutes).

## steri-printer/ — Omega Steri Printer (sterilisation label program, clinic laptop)
- `steri-printer/latest.json` (`stable`) + `steri-printer/releases/<version>.exe`.
- Not encrypted; each release is signed (RSA-3072 over "version + SHA-256"). The program installs only files that match
  the public key built into it, so write access to this repo alone cannot push a program.
- The laptop checks every 30 minutes and installs when the program has not been used for 5 minutes; it rolls back if
  the new version does not start.
