# Planning Posthuis – app-releases

Hier staan de installatiebestanden van de Planning Posthuis-app voor Android, Linux (Ubuntu) en Windows.
Deze repo bevat alleen deze README en releases, geen broncode.

## Downloaden
Ga naar [Releases](https://github.com/stevenakkerman/planning-posthuis-app/releases).

- **Android:** `planning-posthuis-<versie>-android.apk`
- **Ubuntu 22.04 of nieuwer:** `planning-posthuis_<versie>_amd64.deb`
  Installeren: `sudo apt install ./planning-posthuis_<versie>_amd64.deb`
- **Windows 10/11:** `Planning.Posthuis_<versie>_x64-setup.exe`
  Installeert per gebruiker, zonder beheerdersrechten.

De apps werken zichzelf bij via twee bestanden in de nieuwste release ("latest"):
- `latest.json` voor de desktop-app (Linux/Windows);
- `android-latest.json` voor de Android-app.

## Releaseproces
GitHub heeft maar één "latest"-release, en die gebruiken zowel de desktop- als de Android-app.
Daarom bevat **elke** nieuwe release **beide** manifesten:
- `latest.json`
- `android-latest.json`

Verandert een manifest niet, neem het dan ongewijzigd over uit de vorige release.
De downloadadressen in de manifesten wijzen naar de tag van de release waarin het bestand staat.
Een nieuwe release wordt als "latest" gemarkeerd en niet als pre-release.
