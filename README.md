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
- `bilder/` – Logo, Favicon und die Fotos für die Werbemittel
- `werbemittel/` – Meta-Creatives, Facebook-Bilder, Anzeigentexte (s. u.)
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

## Bewerbungseingang (Ländle Kompass)

```js
var WEBHOOK_URL = "https://recruiting.laendle-digital.com/api/eingang/ek_s4dArLgiBqg2X8IhFPvoAw0KrJNIYfCH";
```

Adresse der Stelle „CNC-Dreher (m/w/d)“ im Kompass (Stelle → Einrichtung →
Karriereseite). Weg einer Bewerbung:

1. Karriereseite → Kompass, **„Neue Bewerber“** bei Stengelin (wird
   zurückgehalten, geht nicht automatisch zum Kunden).
2. Prüfung durch uns → „Zum Kunden“ → Kachel/Kundenportal Stengelin.
3. Alle aktiven Portal-Zugänge von Stengelin bekommen eine E-Mail
   (Schalter „E-Mail bei neuer Bewerbung“ im Kompass).

Erfolg zeigt die Seite nur, wenn der Kompass den Eingang bestätigt (2xx).
Bei einem Netzwerkfehler versucht sie es einmal erneut, sonst erscheint die
Fehlermeldung mit der Bewerbungs-Adresse – es geht kein Lead
stillschweigend verloren. Der Kompass lässt Aufrufe von jeder Herkunft zu
(CORS-Vorabprüfung am 11.12.2026: 204, `access-control-allow-origin: *`).

**Achtung:** Jeder vollständige Durchlauf auf der Live-Seite landet als
echte Bewerbung im Kompass – Tests deshalb lokal gegen einen abgefangenen
Endpunkt.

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

Der Kompass erkennt `vorname`, `nachname`, `telefon`, `email` und
`datenschutz` als Standardfelder; `quelle` und `seite` dienen nur der
Herkunft. Alles Weitere (Antworten, `nicht_erfuellt`) steht als „Angaben aus
der Bewerbung“ beim Bewerber.

**Test (gegen abgefangenen Test-Endpunkt):** genau 1 Request je Bewerbung;
„Max" nur in `vorname`, „Mustermann" nur in `nachname`, Telefon nur in
`telefon`, E-Mail nur in `email`. K.-o.-Abbrüche (Frage 1 und 2): 0 Requests.
Fehlerfälle: Server 500 → Fehlermeldung, kein Erfolg; Netzwerk weg → 1
Wiederholung, dann Fehlermeldung; erst weg, dann ok → Erfolg.

Optional: `WEB3FORMS_KEY` für eine E-Mail-Benachrichtigung je Bewerbung
(leer = aus).

## Bildmaterial

Es wurde kein eigenes Bildmaterial hochgeladen. Für die Werbemittel stammen
die Fotos deshalb von **stengelin-gmbh.de** (Originale, nur verkleinert).
Bewusst **nicht** verwendet: Fotos mit Firmen-Polos/-Logo und Teamfotos.

| Datei | Motiv | verwendet in |
|-------|-------|--------------|
| `PS5X6165.jpg` | Dreher an der Mazatrol-Matrix-Steuerung | Creative 01, FB-Titelbild |
| `Qualitaetssicherung.jpg` | Prüfen mit dem Messschieber | Creative 02 |
| `frasen-stengelin-scaled.jpg` | Werkzeugrevolver im Drehzentrum | Creative 03 |
| `PS5X6669-scaled.jpg` | Fertigungshalle | Creative 04 |
| `PS5X6209-1.jpg` | gedrehte Ringe | Creative 05 |

Kommen eigene Fotos dazu: in `bilder/` ablegen, in `MOTIVE` in
`werbemittel/fachkraefte-kompass/build.mjs` den Dateinamen tauschen, neu rendern.

Auf der **Karriereseite** (web-optimierte Fassungen derselben Fotos):

| Datei | Stelle auf der Seite | Quelle |
|-------|----------------------|--------|
| `hero.jpg` (2200 × 920) | Hero, Foto rechts neben dem Text | `PS5X6165.jpg`, links weich auslaufend |
| `stelle.jpg` | Foto-Banner oben in der Stellen-Karte | `PS5X6669-scaled.jpg` |
| `midcta.jpg` | Hintergrund „Mazatrol ist deine Sprache?“ | `frasen-stengelin-scaled.jpg` |

`hero.jpg` wird automatisch erkannt (fehlt es, zeigt der Hero den blaugrauen
Verlauf). Banner und Mid-CTA sind CSS-Hintergründe mit fester Höhe – beim
Nachladen verschiebt sich nichts, das Formular bleibt ruhig.

## Werbemittel (Absender Fachkräfte Kompass)

Die Anzeigen laufen im Design und im Namen von **Fachkräfte Kompass**
(Nachtblau `#0F1B2D`, Blau `#2B59C3`, Hellblau `#7FA2F0`, Plus Jakarta Sans,
Original-Wortmarke). Kein Name und kein Logo von Stengelin, der Arbeitgeber
heißt „Familienbetrieb am Bodensee“.

**Nur die stärksten Benefits.** Das eine krasse Benefit sitzt als großer,
gedrehter Hellblau-Störer auf jedem Motiv: **13 Monatslöhne pro Jahr**
(12 + 0,5 Urlaubsgeld + 0,5 Weihnachtsgeld). Daneben laufen nur noch:
bis 5 % Zulage im Monat (Ø 3,5 %), 30 Tage Urlaub, unbefristeter Vertrag
(laut stengelin-gmbh.de/karriere) und JobRad; die Liste in Motiv 05 zusätzlich
die betriebliche Altersvorsorge.

Bewusst **nicht** beworben: 8 Tage aus Überstunden (vorher erarbeitet, kein
Geschenk, liest sich nach Überstunden), Obstkorb, Wasser, Arbeitskleidung,
Gehörschutz, Essenszuschuss, Feedbackgespräche. Auf der Karriereseite stehen
weiterhin alle Benefits.

| Motiv | Headline | Benefit-Karte | Chips |
|-------|----------|---------------|-------|
| 01 | 13 Monatslöhne. Jedes Jahr. | + bis zu 5 % Zulage | Urlaubsgeld · Weihnachtsgeld · 30 Tage Urlaub |
| 02 | Gute Teile. Gutes Geld. | Bis 5 % Zulage | 30 Tage Urlaub · Unbefristet · JobRad |
| 03 | Mazatrol ist deine Sprache? | Mazatrol Matrix & Smooth | Bis 5 % Zulage · 30 Tage Urlaub · Unbefristet |
| 04 | Arbeiten, wo andere Urlaub machen. | Unbefristeter Vertrag | Bis 5 % Zulage · 30 Tage Urlaub · JobRad |
| 05 | Das bekommst du: (6 Benefits) | Urlaubs- & Weihnachtsgeld | – |

Dateien (je Motiv drei Formate):

- `werbemittel/meta/<motiv>_4x5_1080x1350.png` – Feed
- `werbemittel/meta/<motiv>_9x16_1080x1920.png` – Stories/Reels; oben 250 px
  und unten 330 px ohne Text, Headline endet über der Reels-Linie y 1250
- `werbemittel/meta/<motiv>_quer_1920x1005.png` – Feed 1,91 : 1
- `werbemittel/facebook/profilbild_1080x1080.png` – Wortmarke mittig, rund-sicher
- `werbemittel/facebook/titelbild_1640x856.png` – Inhalt in der Safe Zone
  1092 × 616, unten rechts frei
- `werbemittel/werbetexte.txt` – 3 Anzeigentext-Varianten, mit jedem Motiv
  kombinierbar
- `werbemittel/meta-lead-formular.md` – Meta-Sofortformular zum Reinkopieren:
  nur die 2 K.-o.-Fragen (Mazatrol, 2-Schicht) als Ja/Nein, Datenschutz-Hinweis,
  Danke-Seite; abgestimmt auf die automatische K.-o.-Prüfung im Kompass

Neu rendern (prüft Überlauf, Störer-Überdeckung, Reels-Zone, Safe Zones):

```bash
node werbemittel/fachkraefte-kompass/build.mjs --check
```

## Noch zu prüfen

- **Kompass:** bei Stengelin „Vorqualifizierung“ bzw. „Erst anrufen“ an,
  „Nur Kompass (ohne LeadTable)“ an, „E-Mail bei neuer Bewerbung“ an;
  bei der Stelle Schicht als **Muss**-Kriterium
- **Meta:** Make-Szenario liefert die Formular-Leads an den Kompass;
  Formular unter Einstellungen → Meta der Stelle zugeordnet
- **„Vollzeit"** und **„Früh- und Spätschicht"** sind angenommen (2-Schicht);
  **„Unbefristet"** stammt aus der Benefit-Liste auf stengelin-gmbh.de/karriere
- „Rückmeldung in 2–3 Werktagen" stammt aus der Karriere-FAQ der Website
- Analytics-Snippet am Seitenende (`analytics.laendle-digital.com`,
  `data-website-id="stengelin_gmbh"`) wie bei der Referenzseite – ID ggf.
  im Analytics anlegen oder Snippet entfernen
