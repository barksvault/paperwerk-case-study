# Paperwerk: Case Study

**Rechnungen, die stimmen und nach dir aussehen.** Paperwerk schreibt Angebote und Rechnungen für Selbstständige in Deutschland, prüft die Pflichtangaben nach § 14 UStG und legt die E-Rechnung (ZUGFeRD) gleich mit ins PDF.

**Live:** [paperwerk.online](https://paperwerk.online) · kostenlos testen, ohne Kreditkarte

![Paperwerk Startseite](docs/screenshot.jpg)

---

Dieses Repo ist eine **Case Study ohne Quellcode**: Paperwerk ist ein laufendes Produkt, der Code bleibt privat. Hier zeige ich Aufgabe, Umsetzung und Funktionsumfang.

## Aufgabe

Freelancer verlieren Zeit mit Vorlagen und Formalien, und die E-Rechnungspflicht macht es nicht leichter. Paperwerk soll Rechnungen in Minuten erzeugen, professionell aussehen und formal stimmen. Der Editor soll dabei so wenig im Weg stehen wie möglich.

## Was die App kann

- **Ein Formular, ein Blatt, keine Reiter:** Links stehen die Abschnitte in der Reihenfolge des Blatts, rechts liegt das Blatt. Was links steht, steht rechts auf dem Dokument.
- **Rechnungs-Check nach § 14 UStG:** Die App prüft laufend die Pflichtangaben, zeigt, was fehlt, und springt per Klick ins Feld. Solange etwas fehlt, lässt sich die Rechnung nicht fertigstellen.
- **E-Rechnung:** Die Rechnungsdaten stecken als ZUGFeRD-XML im PDF, eine Datei für Mensch und Software.
- **Abschlag und Schlussrechnung:** Zahlungsplan im Angebot, jeder Abschlag als eigene Rechnung mit eigener Nummer, die Schlussrechnung zieht ab, was schon berechnet ist.
- **Angebot wird Rechnung:** Ein Klick übernimmt Kunde, Positionen und Layout.
- **Eigenes Design:** Vier Vorlagen (Klassisch, Modern, Studio, Raster) mit Logo, Hausfarbe und Schrift. Im Raster liegen zwölf Spalten, in denen sich die Bausteine frei anordnen lassen.
- **Steuerfälle:** Kleinunternehmer nach § 19 UStG, dazu 7 %, Reverse Charge und Ausfuhr.
- **Kunden und Projekte:** Pro Kunde eine Akte mit Adresse, Zahlungsziel, Projekten und allen Dokumenten.
- **DATEV-Export:** Rechnungen als CSV im Buchungsstapel-Format für die Steuerberatung.
- **KI-Hilfe:** Positionen vorschlagen und Texte glätten, wenn man das will.
- **Verträge:** Lizenzvertrag und NDA im selben Layout wie die Rechnungen.

![Editor mit Formular und Blatt](docs/editor.jpg)

![Vorlagen und Raster](docs/vorlagen.jpg)

## Gestaltung

Die Oberfläche ist hell, ruhig und typografisch geführt, das Blatt steht im Mittelpunkt. Beispieldaten auf der Seite sind erfunden.

## Tech-Stack

| Bereich | Technologie |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| State und Daten | TanStack Query, React Hook Form, Zod |
| Editor | Tiptap |
| Backend | Supabase mit Postgres, Auth, Row Level Security und Storage |
| Serverlogik | Edge Functions für PDF, ZUGFeRD, KI, E-Mail-Queue und Stripe-Webhooks |
| Payments | Stripe |
| Tests | Vitest, Testing Library |

## Arbeitsweise

Paperwerk ist mit KI-gestützter Entwicklung entstanden (Lovable, Claude Code, Cursor). Ich habe Architektur, Datenmodell und UX vorgegeben und den generierten Code geprüft und überarbeitet, bevor er geblieben ist.

---

Gebaut von **Barkley Taylor** · [Studio Odiri](https://studio-odiri.com)

<sub>Texte und Screenshots dieser Case Study: Barkley Taylor. Inhalte, Marken und Werke auf den gezeigten Seiten gehören den jeweiligen Inhabern. Alle Rechte vorbehalten.</sub>
