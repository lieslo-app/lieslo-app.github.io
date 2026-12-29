# Lieslo-Website

Adresse: https://lieslo-app.github.io (Englisch, Deutsch unter `/de/`)
Datenschutz: https://lieslo-app.github.io/en/privacy.html (Englisch) · https://lieslo-app.github.io/datenschutz.html (Deutsch)
Impressum: https://lieslo-app.github.io/en/legal-notice.html (Englisch) · https://lieslo-app.github.io/impressum.html (Deutsch)
Nutzungsbedingungen: https://lieslo-app.github.io/en/terms.html (Englisch) · https://lieslo-app.github.io/de/nutzungsbedingungen.html (Deutsch)
Presse: https://lieslo-app.github.io/en/press.html (Englisch) · https://lieslo-app.github.io/de/press.html (Deutsch)

Die Seite liegt bei GitHub Pages (Organisation `lieslo-app`, Repository `lieslo-app.github.io`, öffentlich).
Hier darf nichts Geheimes hinein: kein Code der App, keine Schlüssel, keine Passwörter.

## So änderst du die Website

**Seit 1.7.1 werden die Seiten erzeugt** (Sprachen in eigenen Ordnern, z. B. `/fr/help.html`). Nicht die HTML-Dateien hier ändern,
sondern die Texte im App-Projekt: `BenachrichtigungsApp\werkzeuge\website\texte\<sprache>` (Menünamen kommen als Platzhalter
direkt aus den `strings.xml` der App). Danach im Ordner des App-Projekts `node werkzeuge/website/bauen.js` ausführen – das Skript
schreibt alle Seiten hierher und prüft Links. Nur `style.css`, `icon.svg`, `fonts/`, `en/index.html` und diese Datei sind von Hand. Den Ordner `press/` erzeugt
`python -I werkzeuge/website/presse.py` (vor `bauen.js` ausführen).
`icon-48.png`, `icon-192.png`, `apple-touch-icon.png` und die Vorschaubilder in `share/` erzeugt `python -I werkzeuge/website/bilder.py`
(nur nötig, wenn sich App-Symbol oder Banner-Texte ändern; dauert einige Minuten).

1. Texte ändern und bauen (siehe oben).
2. PowerShell in diesem Ordner öffnen und eingeben:

   ```
   git add -A
   git commit -m "Kurz beschreiben, was geändert wurde"
   git push
   ```

3. Nach 1–2 Minuten ist die neue Fassung online. Im Browser neu laden (falls alt: Strg + F5).

## Gut zu wissen

- **Englisch ist Standard.** Jede Seite gibt es einzeln je Sprache, die Sprachauswahl oben rechts (Weltkugel) wechselt zum Gegenstück.
  Andere Sprachen: `/<code>/index.html`, `/<code>/help.html`, `/<code>/privacy.html` (Codes wie in `Links.kt` der App).
  Englisch: `index.html`, `en/help.html`, `en/privacy.html`, `en/legal-notice.html`, `en/terms.html`, `404.html`.
  Deutsch: `de/index.html`, `hilfe.html`, `datenschutz.html`, `impressum.html`, `de/nutzungsbedingungen.html`.
  Änderungen an Hilfe, Datenschutz, Impressum oder Nutzungsbedingungen immer in **beiden** Sprachen machen.
- **Nur Deutsch und Englisch:** Impressum, Nutzungsbedingungen und Presse-Seite. Die anderen Sprachen verlinken das englische Impressum;
  die Links zu Nutzungsbedingungen und Presse gibt es nur in der deutschen und englischen Fußzeile.
- **Presse-Seite** (`en/press.html`, `de/press.html`): Kurztext, Fakten, Bilder, Pressepaket (ZIP) und Kontakt.
  Bilder und ZIP liegen in `press/` und kommen aus den Store-Bildern (`Lieslo-Store`) und dem App-Symbol.
  Der Text im ZIP wird aus der Seite erzeugt. Ändern sich Version, Preis, Starttermin oder Store-Bilder:
  Texte anpassen, erst `presse.py`, dann `bauen.js` ausführen. Der Store-Knopf folgt dem Schalter `STORE_STUFE`
  (Link mit `utm_source=presse`).
- **Vorschaubild für geteilte Links:** Wer einen Link in WhatsApp, Instagram usw. teilt, sieht `share/<sprache>.jpg` (1200 × 630)
  mit Titel und Beschreibung der Seite. Messenger merken sich die alte Vorschau oft eine Weile.
- **Store-Knopf:** Seit dem 29.12.2026 steht `STORE_STUFE` auf `live` (Lieslo ist bei Google Play).
- **Nutzungsbedingungen sind fertig** (seit 03.12.2026, ohne Vermerk „Entwurf“). Sie sind für Suchmaschinen freigegeben
  und stehen in der `sitemap.xml`. Maßgeblich ist die deutsche Fassung.
- Diese Adressen öffnet die App 1.5.2 fest, nicht umbenennen: `datenschutz.html`, `datenschutz.html#en`,
  `hilfe.html`, `en/help.html`. `#en` leitet ein Mini-Skript in `datenschutz.html` auf `en/privacy.html` weiter
  (genauso `impressum.html#en`). `en/index.html` leitet nur noch auf `/` weiter.
- Persönliche Angaben: im Impressum einmal am Seitenende, in der Datenschutzerklärung als letzter Abschnitt
  „Verantwortlicher“ / „Controller“ (ohne Telefon). E-Mail/Telefon als HTML-Zeichen-Codes schreiben,
  Impressum und Datenschutz (alle Sprachen) haben `noindex`. In der englischen Fußzeile heißt der Link
  „Legal notice (Impressum)“, damit deutsche Besucher es sofort finden.
- **Social-Media-Profile:** Das Impressum gilt auch für die Profile bei Instagram, TikTok und YouTube (Satz im Impressum).
  Die Datenschutzerklärung hat dazu in jeder Sprache den Abschnitt 3. Ändern sich Profile oder Plattformen: beides anpassen.
- **Übersetzungsfehler melden:** Am Ende jeder Hilfe-Seite steht ein Satz mit E-Mail-Link (Betreff „Translation – Sprachcode“).
  Das Bau-Skript hängt ihn selbst an, der Text steht je Sprache in `seite.json` (`sprachfehler`, `sprachfehler_link`).
- Bei Änderungen der App (Berechtigungen, Speicherdauer, Menünamen) auch Hilfe und Datenschutz anpassen
  und in der Datenschutzerklärung das Datum „Stand“ aktualisieren.
- Fremde Adressen sind nur als normale Links erlaubt und stehen im Bau-Skript auf einer Liste (Google, GitHub,
  Instagram, TikTok). Keine Cookies, kein Tracking, keine Schriften, Skripte oder Bilder von fremden Servern.
- Die Commits laufen unter dem Namen „Lieslo“ mit der anonymen GitHub-Adresse, nicht mit deiner privaten E-Mail.
