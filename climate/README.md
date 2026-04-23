# Climate Stakeholder & Funding Database

Arbeitsverzeichnis für die systematische Kartografie relevanter Akteure,
Förderprogramme, Influencer:innen und Antragsentwürfe im Bereich Klimaschutz.

## Ziel

> Relevante Projekte finden und Anträge schreiben, die **nicht halluziniert**,
> sondern auf echten, belegten Fakten basieren.

## Struktur

```
climate/
├── stakeholders/        1 Markdown-Datei je Organisation (flach).
│                        Kategorisierung per Tag im Frontmatter.
├── funding-programs/    1 Markdown-Datei je Programm + master.csv.
│                        Hartes Filterkriterium: german_eligible = true.
├── applications/        Antragsentwürfe.
│   ├── drafts/
│   └── submitted/
├── sources/             Zentrale Bibliografie.
├── schemas/             Frontmatter-Spezifikation + Templates.
│   └── templates/
└── scripts/             Später: NoCoDB-Import, CSV-Export.
```

## Arbeitsprinzipien

1. **Flache Struktur, Tags statt Ordner.** Ein Stakeholder = eine Datei in
   `stakeholders/`, egal ob NGO, Forschung, Stiftung. Kategorisierung läuft
   über `stakeholder_type` und `tags` im YAML-Frontmatter. So bleibt alles
   filterbar und lässt sich 1:1 in NoCoDB als Views abbilden.

2. **Strikte Quellen-Policy.** Jede faktische Aussage im Fließtext braucht
   einen Eintrag unter `sources:` im Frontmatter oder einen Verweis in
   `sources/bibliography.md`. Unbekannte Felder bleiben `TBD`.

3. **Verifikationsdatum.** Jede Datei trägt `last_verified: YYYY-MM-DD`.
   Follower-Zahlen bei Influencern: eigenes `followers_verified_at` pro
   Plattform, nach 90 Tagen gilt die Zahl als veraltet.

4. **Sprache.** Frontmatter-Keys englisch (maschinenlesbar, NoCoDB-kompatibel),
   Werte und Inhalt deutsch.

5. **Nichts doppelt pflegen.** Ein starker Partner hat *ein*
   Stakeholder-Dokument und *ein* `partner_org`-Dokument, die über
   `linked_stakeholder` verbunden sind.

## Nutzung

- **"Gib mir 5 Influencer zum Thema X"** → ich recherchiere gezielt, lege
  pro Person eine Datei in `stakeholders/` (type: `media` oder eigener
  Influencer-Eintrag) an, verifiziere per WebFetch, trage Quellen ein.
- **"Welche Programme passen zu Projekt Y?"** → Filter auf
  `funding-programs/master.csv` (`german_eligible=true`, Topic-Match), dann
  Detail-Dokumente lesen.
- **"Entwurf für Antrag bei Programm Z"** → Template aus
  `schemas/templates/application.md` kopieren, nur mit Fakten aus
  verknüpften Dokumenten füllen.

## NoCoDB-Anbindung

Vorgesehen, sobald der NoCoDB-MCP-Server angeschlossen ist. Bis dahin:
`master.csv` als Austauschformat, Import-Skript in `scripts/` folgt bei
Bedarf.

## Status

Gerüst + kleine verifizierte Seed-Liste. Befüllung erfolgt iterativ auf
konkrete Anfrage.
