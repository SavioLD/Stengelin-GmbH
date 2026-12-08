# Stengelin – Karriereseite CNC-Dreher (m/w/d)

Recruiting-Landingpage der **Stengelin GmbH Metallbearbeitung**, Deggenhausertal.
Ausgeschriebene Stelle: **CNC-Dreher (m/w/d)** – und ausschließlich diese.
Kein Stellen-Auswahlschritt, keine Initiativbewerbung, keine Verlinkung auf
andere Vakanzen (auch nicht auf stengelin-gmbh.de/karriere/).

Aufbau 1:1 nach der ALWA-Seite (`saviold.github.io/alwa-gmbh`):
Topbar → Hero → Trust-Band → Stelle → Benefits → Ablauf → Mid-CTA →
Bewerbung (Formular) → FAQ → Footer, dazu Sticky-CTA auf Mobil.

## Inhalt

- `index.html` – die komplette Seite (self-contained, kein Build-Schritt)
- `bilder/` – Logo, Favicon; hier kommt das Bildmaterial hin
- `.nojekyll` – GitHub Pages liefert die Dateien 1:1 aus

Live: `https://saviold.github.io/Stengelin-GmbH/`
(Repo-Settings → Pages → Deploy from a branch → `main` / `/root`)

## CI

Alle Farben und Schriften stehen **nur** im `:root`-Block oben in `index.html`.
Ausgelesen aus dem Elementor-Kit von stengelin-gmbh.de:

| Variable | Wert | Herkunft |
|----------|------|----------|
| `--brand` | `#4C5B61` | CI-Primär (Blaugrau) |
| `--brand-900` | `#26343A` | dunkles Blaugrau (Headlines, Hero, Footer) |
| `--petrol` | `#084D5C` | CI-Farbe Petrol |
| `--accent` | `#EC6625` | CI-Akzent Orange – nur für Buttons/CTAs |
| `--f-display` / `--f-body` | Outfit | CI-Schrift der Website |

Grundton bewusst **blaugrau**; Orange nur als Handlungsfarbe. Das Logo-Grün
`#00A87A` steckt nur im Original-Logo, nicht in der Seite.

Logo: `bilder/stengelin_logo.png` (Topbar) und `bilder/stengelin_logo_weiss.png`
(Hero, Footer) – Originaldateien von stengelin-gmbh.de, unverändert.

## Vorfilterung (Screening)

Vier Fragen, **eine pro Schritt**, danach die Kontaktdaten (5 Schritte).

| # | Frage | Kategorie | Erfüllt bei |
|---|-------|-----------|-------------|
| 1 | Programmierst du in Mazatrol Matrix oder Smooth? | **Pflicht** | „Ja, sicher" oder „Ja, Grundkenntnisse" |
| 2 | Kannst du im 2-Schicht-Betrieb arbeiten? | **Pflicht** | „Ja, das passt" oder „Ja, schon im Schichtbetrieb" |
| 3 | Abgeschlossene Ausbildung in einem Metallberuf? | optional | „Ja, Zerspanungsmechaniker/in" oder „Ja, anderer Metallberuf" |
| 4 | Kenntnisse an Koordinatenmessgeräten (KMG)? | optional | „Ja, selbstständig" oder „Ja, Grundkenntnisse" |

- **Pflichtfrage nicht erfüllt** → Bewerbung endet sofort, freundlicher
  Abschlusshinweis (nennt das fehlende Kriterium), keine weiteren Schritte,
  keine anderen Stellen, **nichts wird gesendet**.
- **Optionale Frage nicht erfüllt** → geht normal weiter; die Antwort wird mit
  `– nicht erfüllt` markiert übertragen und im Feld `nicht_erfuellt` gelistet.

Konfiguration im `<script>` (`var QUESTIONS`). Welche Antwort erfüllt, steht
am Radio-Input als `data-ok="1"`.

Kein Lebenslauf-Upload, keine Dateianhänge. Nur berufsbezogene Fragen (AGG).

## Mobile Laufruhe

Schrittwechsel = reiner Klassenwechsel. **Kein** `scrollTo`, **kein**
`scrollIntoView`, **kein** `focus()`, kein Reload, kein Hash-Sprung. Der
Formularinhalt hat eine **feste Höhe** über alle Schritte inkl. Bestätigung
(`--form-h` / `--form-h-mobile`) – Fortschritt und Weiter-Button stehen immer
an derselben Stelle.

Gemessen in Chromium mit Touch-Emulation, kompletter Weg Frage 1 → Bestätigung
(per Tap):

| Viewport | scrollY | Kartenhöhe | Weiter-Button | Topbar + Karte |
|----------|---------|------------|---------------|----------------|
| 360 × 640 | konstant | 489 px, konstant | fix | 556 px |
| 375 × 667 | konstant | 489 px, konstant | fix | 556 px |
| 390 × 844 | konstant | 489 px, konstant | fix | 556 px |
| 412 × 915 | konstant | 489 px, konstant | fix | 556 px |
| 414 × 896 | konstant | 489 px, konstant | fix | 556 px |

Jeder Schritt passt ohne Scrollen ins Bild, kein Schritt läuft über.
Kein horizontaler Überlauf von 320 bis 414 px.

## Lead Table

```js
var WEBHOOK_URL = ""; /* <- URL der Lead-Table-Kachel hier eintragen */
```

**Die Webhook-URL fehlt noch.** Solange das Feld leer ist, sendet die Seite
nichts und zeigt beim Absenden eine Fehlermeldung mit der Bewerbungs-Adresse –
es geht kein Lead stillschweigend verloren.

Gesendet wird **nur** bei abgeschlossener, qualifizierter Bewerbung, als JSON
per POST. Jedes Feld genau einmal, Vor- und Nachname getrennt, **kein**
`name` / `fullname` / `vollstaendiger_name`:

```json
{
  "vorname": "Max",
  "nachname": "Mustermann",
  "telefon": "0151 23456789",
  "email": "max.mustermann@beispiel.de",
  "stelle": "CNC-Dreher (m/w/d)",
  "mazatrol": "Ja, sicher – erstellt Programme selbst",
  "schichtbereitschaft": "Ja, arbeitet bereits im Schichtbetrieb",
  "ausbildung": "Nein, Können aus der Praxis – nicht erfüllt",
  "kmg": "Nein, bisher nur mechanische Messmittel – nicht erfüllt",
  "nicht_erfuellt": "Ausbildung Metallberuf, KMG-Kenntnisse",
  "datum": "08.12.2026",
  "datenschutz": "Ja (Einwilligung mit Absenden, Art. 6 Abs. 1 lit. a DSGVO)",
  "quelle": "Karriere-Landingpage Stengelin",
  "seite": "https://saviold.github.io/Stengelin-GmbH/?utm_…"
}
```

Feldnamen nach der Konvention der bestehenden Lead-Table-Anbindungen
(ALWA, Schanbacher): `vorname`, `nachname`, `telefon`, `email` als
Standardfelder, alles Weitere als Zusatzfelder.

**Test (gegen abgefangenen Test-Endpunkt):** genau 1 Request je Bewerbung;
„Max" nur in `vorname`, „Mustermann" nur in `nachname`, Telefon nur in
`telefon`, E-Mail nur in `email`. K.-o.-Abbrüche (Frage 1 und 2): 0 Requests.
Der Test mit der echten Kachel folgt, sobald die URL eingetragen ist.

Optional: `WEB3FORMS_KEY` für eine E-Mail-Benachrichtigung je Bewerbung
(leer = aus).

## Bildmaterial

Fotos in `bilder/` hochladen (Dateinamen egal). Danach werden sie eingebunden:
Hero-Foto (als `bilder/hero.jpg` wird es automatisch erkannt), Creatives,
Facebook-Bilder. Bis dahin zeigt der Hero den blaugrauen Verlauf mit
Logo-Motiv.

## Noch zu prüfen

- **Webhook-URL** der Lead-Table-Kachel eintragen (s. o.)
- **„Vollzeit"** und **„Früh- und Spätschicht"** sind angenommen (2-Schicht);
  **„Unbefristet"** stammt aus der Benefit-Liste auf stengelin-gmbh.de/karriere
- „Rückmeldung in 2–3 Werktagen" stammt aus der Karriere-FAQ der Website
- Analytics-Snippet am Seitenende (`analytics.laendle-digital.com`,
  `data-website-id="stengelin_gmbh"`) wie bei der Referenzseite – ID ggf.
  im Analytics anlegen oder Snippet entfernen
