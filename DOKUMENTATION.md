# Deutschunterricht Joost – Website

**Stand:** 09.12.2026 (Entwurf, noch nicht live)

**Gebaut mit:** Claude (Claude-Code-Sitzung, Dezember 2026), als inhaltliche
Schwester-Website von lebensberatung-joost.de mit identischem Design.

## 1. Überblick

Website für **privaten Deutschunterricht** von Elske Joost (Trier): Einzelunterricht
für Erwachsene (Deutsch als Fremdsprache, Alltag und Beruf, Konversation) und
Nachhilfe für Schülerinnen und Schüler – online per Video oder persönlich in Trier.
Erstes Kennenlerngespräch kostenlos. Zielgruppe auch Lernende aus Luxemburg/Region.

## 2. Technik & Architektur

Reines statisches HTML + CSS (Design 1:1 von lebensberatung-joost.de übernommen:
Creme/Waldgrün/Terrakotta, Serifen-Überschriften). Kontaktformular über die
Netlify-Formularfunktion (`/danke/` als Bestätigungs-/Zählseite). Kein Tracking,
kein Cookie-Hinweis nötig.

## 3. Dateistruktur

| Datei/Ordner | Zweck |
|---|---|
| `index.html` | Startseite: Angebot (3 Karten), Arbeitsweise, Über-mich-Teaser, Kontakt |
| `ueber-mich/` | Porträtseite Elske Joost |
| `ablauf-honorar/` | Ablauf, Honorar-Hinweis und FAQ (mit FAQ-Strukturdaten) |
| `kontakt/`, `danke/` | Kontaktformular und Bestätigungsseite (noindex) |
| `impressum.html`, `datenschutz.html` | Rechtstexte (angepasste Kopien der Beratungs-Website) |
| `stil.css`, `favicon.svg`, `bilder/` | Design und Bilder |
| `robots.txt`, `sitemap.xml`, `netlify.toml`, `404.html` | Suchmaschinen & Hosting |

## 4. Offene Punkte (vor Livegang klären)

- **Domain** festlegen und registrieren (Arbeitsannahme im Code:
  deutschunterricht-joost.de – alle Canonical-/Sitemap-Angaben dann ggf. anpassen).
- **Honorar**: aktuell bewusst ohne Preis („besprechen wir im Kennenlerngespräch“);
  konkrete Preise wären für Anfragen und KI-Suchen stärker.
- **Netlify**: eigenes Projekt anlegen, Formular-Erkennung aktivieren (!),
  E-Mail-Benachrichtigung einrichten, Domain verbinden.
- Eventuell eigenes Foto/Hero-Bild für den Unterrichtskontext.

## 5. Änderungsprotokoll

| Datum | Änderung |
|---|---|
| 09.12.2026 | Lebenslauf eingearbeitet: BAMF-Zulassung prominent (Startbereich, Fakten-Leiste, Strukturdaten), Stationen VHS Trier/Bürgerservice/CEB Akademie (2015–2026), 47 Jahre Schuldienst (1965–2012), PH Trier. Angebots-Karten neu: Alltag &amp; Beruf (A1–B2), Prüfungen &amp; Einbürgerungstest, Alphabetisierung. Online-Einzelunterricht als bevorzugte Form, Termine vorzugsweise nachmittags, drei neue FAQ. |
| 03.12.2026 | Erstfassung: Startseite + 4 Unterseiten + Rechtsseiten, Design und Bilder von lebensberatung-joost.de übernommen, SEO/GEO-Grundausstattung (Meta, Strukturdaten, FAQ, Fakten-Leiste, Sitemap). |
