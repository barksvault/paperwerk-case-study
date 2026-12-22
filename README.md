# Paperwerk: Case Study

**Rechnungen, die nach dir aussehen.** Paperwerk schreibt Angebote und Rechnungen für Selbstständige in Deutschland, prüft die wichtigsten Pflichtangaben nach § 14 UStG und legt die E-Rechnung (ZUGFeRD) gleich mit ins PDF.

**Live:** [paperwerk.online](https://paperwerk.online) · kostenlos starten, ohne Zahlungsmittel

[![Paperwerk Startseite: Name eintippen, Farbe wählen, das Blatt passt sich an](docs/screenshot.jpg)](https://paperwerk.online)

---

Dieses Repo ist eine **Case Study ohne Quellcode**: Paperwerk ist ein laufendes Produkt, der Code bleibt privat. Hier zeige ich Aufgabe, Umsetzung und Funktionsumfang.

## Aufgabe

Selbstständige verlieren Zeit mit Vorlagen und Formalien, und die E-Rechnungspflicht macht es nicht leichter. Paperwerk soll Rechnungen in Minuten erzeugen, nach der eigenen Firma aussehen und formal stimmen.

## Die Startseite erklärt das Produkt am eigenen Blatt

Statt Funktionen aufzuzählen, lässt die Seite Besucher ausprobieren. Man tippt den Namen der eigenen Firma ein und wählt eine Farbe, und ein bewegliches 3D-Blatt übernimmt beides. Beim Scrollen wird aus dem Angebot eine Rechnung, sie wird geprüft, zeigt ihre E-Rechnung im Gegenlicht und bekommt am Ende den Stempel „Bezahlt“. Mengen und Positionen lassen sich direkt auf der Seite ändern.

## Was die App kann

- **Übersicht:** offen, überfällig, bezahlt. Ist das Geld da, hakt man die Rechnung direkt in der Liste ab.
- **Angebot wird Rechnung:** Kunde, Positionen und Layout kommen mit, einzelne Positionen lassen sich abwählen.
- **Abschlag und Schlussrechnung:** Zahlplan im Angebot, jeder Abschlag als eigene Rechnung, die Schlussrechnung zieht alles mit Steueranteil ab.
- **Rechnungs-Check:** feste Regeln nach § 14 UStG, ohne KI. Was fehlt, steht vor dem Fertigstellen da.
- **E-Rechnung:** die Rechnungsdaten liegen als ZUGFeRD-XML im PDF, eine Datei für Mensch und Software.
- **Storno:** eigene Stornorechnung mit eigener Nummer, das Original bleibt unverändert.
- **Eigenes Design:** sechs Vorlagen (Klassisch, Modern, Studio, Spalte, Band, Beleg) mit Logo, Hausfarbe und Schrift.
- **Steuerfälle:** 19 %, 7 %, Kleinunternehmer nach § 19 UStG, Reverse Charge und Ausfuhr.
- **Auswertung und DATEV-Export:** Umsatz und Umsatzsteuer je Monat und Quartal, Buchungsstapel und PDFs als ZIP für die Steuerberatung.
- **Einlesen:** alte Rechnungen und Angebote als PDF übernehmen, Positionen aus einem Satz erzeugen.
- **Verträge:** Lizenzvertrag und NDA im selben Layout wie die Rechnungen.

### Übersicht

![Übersicht mit offenen, überfälligen und bezahlten Rechnungen](docs/uebersicht.jpg)

### Editor

![Editor: links das Formular, rechts das Blatt](docs/editor.jpg)

### Vorlagen

![Sechs Vorlagen mit eigener Hausfarbe](docs/vorlagen.jpg)

### Abschläge und Schlussrechnung

![Zahlplan mit zwei Abschlägen und Schlussrechnung](docs/abschlag.jpg)

### Auswertung

![Auswertung mit bezahlten Rechnungen je Monat](docs/auswertung.jpg)

<sub>Firmen, Kunden und Beträge in den Bildern sind erfunden.</sub>

## Gestaltung

Die Startseite ist kräftig und verspielt, die App dahinter hell und ruhig. Beide teilen sich Schrift und Zeichen, und das Blatt steht überall im Mittelpunkt.

## Tech-Stack

| Bereich | Technologie |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, Radix UI |
| 3D und Bewegung | Three.js, GSAP, Framer Motion |
| State und Daten | TanStack Query, React Hook Form, Zod |
| Editor | Tiptap, dnd kit |
| Backend | Supabase mit Postgres, Auth, Row Level Security und Storage |
| Serverlogik | Edge Functions für PDF, ZUGFeRD, KI, E-Mail-Queue und Stripe-Webhooks |
| Payments | Stripe |
| Tests | Vitest, Testing Library, Playwright |

## Arbeitsweise

Paperwerk ist mit KI-gestützter Entwicklung entstanden (Lovable, Claude Code, Cursor). Ich habe Architektur, Datenmodell und UX vorgegeben und den generierten Code geprüft und überarbeitet, bevor er geblieben ist.

---

Gebaut von **Barkley Taylor** · [Studio Odiri](https://studio-odiri.com)

<sub>Texte und Screenshots dieser Case Study: Barkley Taylor. Inhalte, Marken und Werke auf den gezeigten Seiten gehören den jeweiligen Inhabern. Alle Rechte vorbehalten.</sub>
