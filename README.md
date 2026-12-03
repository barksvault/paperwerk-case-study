# Paperwerk: Case Study

**Rechnungs- und Dokumenten-Workspace für Freelancer.** Angebote, Rechnungen, Verträge und NDAs direkt im Browser erstellen, mit KI-Unterstützung, als PDF und als ZUGFeRD-E-Rechnung.

**Live:** [paperwerk.online](https://paperwerk.online)

![Paperwerk](docs/screenshot.jpg)

---

Dieses Repo ist eine **Case Study ohne Quellcode**: Paperwerk ist ein laufendes Produkt, der Code bleibt privat. Hier zeige ich Aufgabe, Umsetzung und Funktionsumfang.

## Aufgabe

Freelancer verlieren Zeit mit Vorlagen und Formalien. Paperwerk soll Dokumente in Sekunden erzeugen, professionell aussehen und die E-Rechnungspflicht abdecken.

## Was die App kann

- **Dokumente:** Angebote, Rechnungen, Verträge und NDAs mit eigenen Vorlagen, Schriften und Markenfarben
- **E-Rechnung:** ZUGFeRD-XML für die E-Rechnungspflicht
- **PDF-Erzeugung:** mehrseitige Layouts mit eigener Seitenumbruch-Logik, mit Tests abgesichert
- **KI-Assistenz:** Texte verbessern, Angebotstexte und Verträge generieren, Rechnungspositionen aus Dokumenten auslesen, Dokumente vor dem Versand prüfen
- **Versand und Tracking:** Rechnungen per E-Mail, Online-Ansicht per Link, Status "gesehen"
- **Kunden und Auswertung:** Kundenverwaltung, Umsatz-Analytics, DATEV-Export für den Steuerberater
- **Abos:** Stripe Checkout und Kundenportal
- **Mehrsprachig:** Deutsch, Englisch, Französisch, Spanisch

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
