# calemera-data

Data file of the themed calendars (holidays, religious feasts, sports fixtures) used by the Calèmera iOS app.

- `calendars.bin`: the calendars (`format`, `minimumAppVersion`, `version`, `generated`), compressed and sealed for the app.
- `calendars.bin.sig`: Ed25519 signature (base64) of the exact bytes of `calendars.bin`. The app accepts the file only if the signature matches the public key built into it.

Also the pages of [calemera.vmsalerno.me](https://calemera.vmsalerno.me/): home, privacy, support and the press kit in seven languages.

Published automatically; please do not edit by hand. Only fixtures and dates confirmed by official sources are included.
