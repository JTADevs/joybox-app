# joybox-app

Strona z linkami do aplikacji „JoyBox – gry imprezowe” w App Store i Google Play, do linku w bio (TikTok, Instagram).

- Adres: https://jtadevs.github.io/joybox-app/
- Na iPhonie od razu przekierowuje do App Store, na Androidzie do Google Play, na komputerze pokazuje oba przyciski.
- Źródło ruchu ustawia parametr `src` (domyślnie `tiktok`), np. `https://jtadevs.github.io/joybox-app/?src=instagram`. Trafia on do linków kampanii:
  - App Store: `ct=<src>_bio`. Żeby Apple przypisało pobrania do kampanii, trzeba jeszcze dodać `pt` (identyfikator dostawcy z generatora linków kampanii w App Store Connect).
  - Google Play: `referrer=utm_source=<src>&utm_medium=bio&utm_campaign=profil`.
- Bez analityki i bez ciasteczek. Hosting: GitHub Pages z gałęzi `main`.
