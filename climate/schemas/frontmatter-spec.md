# Frontmatter-Spezifikation

Dieses Dokument definiert die verbindlichen YAML-Frontmatter-Felder für alle
Entitäten in `climate/`. Keys sind **englisch** (maschinenlesbar, später
NoCoDB-kompatibel), Feldwerte und Fließtext sind **deutsch**.

## Anti-Halluzinations-Regeln (gelten für alle Dateien)

1. Jede faktische Aussage braucht einen Eintrag unter `sources` (URL + `accessed`-Datum).
2. Unbekannte Felder bleiben `TBD` — nicht raten, nicht weglassen.
3. Jedes Dokument trägt ein `last_verified`-Datum (ISO 8601).
4. Änderungen mit neuem Verifikationsdatum aktualisieren.
5. Zitate aus Quellen immer als `>`-Blockzitat mit Quellenverweis.
6. **Sackgassen explizit dokumentieren**: Wenn Portal gesperrt, Login verlangt
   oder PDF nicht auffindbar ist, wird das in `access_status` + im Abschnitt
   "Offene Punkte" festgehalten. Kein stilles Scheitern.
7. **Teilinformationen sind wertvoll**: Lieber ein `partial`-Eintrag mit
   belegten Fakten als ein leerer Eintrag oder ein halluzinierter
   Volldatensatz. Der Status `research_completeness` macht das sichtbar.
8. **Automatische Eskalation bei Blockern**: Wenn ein Primärzugriff
   fehlschlägt (403, Paywall, Login-Wall, Redirect-Loop, Suchfehler),
   wird *automatisch* mindestens ein alternativer Weg versucht:
   Archive.org-Snapshot, Wikidata, Google Scholar, Crossref, Semantic
   Scholar, Verlag-Pressemitteilung, Sekundärquelle. Bei komplexen
   Fällen wird ein Subagent mit dem Alternativauftrag gestartet. Erst
   wenn auch das fehlschlägt, wird das Feld `TBD` gesetzt — mit
   Eintrag im `research_log`, der die Versuchskette beschreibt.
9. **`research_log` ist Pflicht bei `partial` und `stub`**: Das Feld
   erklärt in Prosa, welche Lücken warum bestehen und welche Wege
   versucht wurden. Bei `verified` darf es fehlen.

---

## Gemeinsame Felder (alle Entitäten)

| Feld            | Typ        | Pflicht | Beschreibung                                       |
|-----------------|------------|---------|----------------------------------------------------|
| `id`            | string     | ja      | Slug, eindeutig, kebab-case (z. B. `pik-potsdam`)  |
| `entity_type`   | enum       | ja      | `stakeholder` \| `funding_program` \| `influencer` \| `partner_org` \| `application` \| `publication` \| `conference` |
| `name`          | string     | ja      | Offizieller Name                                   |
| `last_verified` | date       | ja      | ISO 8601 (YYYY-MM-DD)                              |
| `sources`       | list       | ja      | Liste aus `{url, title, accessed}`                 |
| `tags`          | list       | nein    | Freie Tags für Kategorisierung und Filter          |
| `research_completeness` | enum | ja   | `stub` (Name + 1 Quelle) \| `partial` (Kernfelder belegt, Lücken bekannt) \| `verified` (alle Pflichtfelder belegt) |
| `research_log`  | string     | bedingt | Prosa: welche TBDs bestehen, was wurde versucht, warum es scheiterte. **Pflicht wenn `research_completeness != verified`.** |
| `why_relevant`  | string     | ja      | 1–3 Sätze evidenzbasierte Kernbegründung: warum relevant für uns |

## Stakeholder (`entity_type: stakeholder`)

| Feld                 | Typ    | Pflicht | Beschreibung                                               |
|----------------------|--------|---------|------------------------------------------------------------|
| `stakeholder_type`   | enum   | ja      | `ngo` \| `research` \| `foundation` \| `gov_agency` \| `company` \| `think_tank` \| `media` \| `network` |
| `country`            | string | ja      | ISO 3166-1 alpha-2 (z. B. `DE`) oder `EU`, `INT`           |
| `website`            | url    | ja      | Offizielle Website                                         |
| `focus_areas`        | list   | ja      | z. B. `["Klimapolitik", "Energiewende"]`                   |
| `key_people`         | list   | nein    | Namen + Rolle (nur mit Quelle!)                            |
| `affiliation_primary`| string | nein    | Haupt-Trägerschaft / Dachverband, falls zutreffend         |
| `city_country`       | string | nein    | Ort, Land (z. B. `Potsdam, DE`)                            |
| `contact_found`      | string | nein    | Was wir an Kontakt haben: E-Mail, Pressestelle, Formular-URL, "nichts" |
| `partner_fit_notes`  | string | nein    | Passung zu typischen EU-/BMBF-Konsortien (kurz)            |
| `partner_potential`  | enum   | nein    | `high` \| `medium` \| `low` \| `unknown`                   |
| `funding_role`       | enum   | nein    | `funder` \| `grantee` \| `both` \| `none` \| `unknown`     |
| `authority_type`     | enum   | nein    | `activist` \| `scientist` \| `journalist` \| `author` \| `policy_maker` \| `business_leader` \| `educator` \| `institutional` |

## Funding Program (`entity_type: funding_program`)

| Feld                         | Typ     | Pflicht | Beschreibung                                        |
|------------------------------|---------|---------|-----------------------------------------------------|
| `funder`                     | string  | ja      | Träger (z. B. `EU-Kommission`, `DBU`)               |
| `country`                    | string  | ja      | Land oder `EU`, `INT`                               |
| `german_eligible`            | boolean | ja      | **Hartes Ausschlusskriterium**                      |
| `target_group`               | list    | ja      | z. B. `["NGO", "KMU", "Forschung"]`                 |
| `funding_min_eur`            | number  | nein    | Mindest-Fördersumme in EUR                          |
| `funding_max_eur`            | number  | nein    | Höchst-Fördersumme in EUR                           |
| `co_funding_required_pct`    | number  | nein    | Eigenanteil in Prozent                              |
| `equity_required_notes`      | string  | nein    | Freitext-Beschreibung des Eigenmittelbedarfs (wenn nicht nur %) |
| `partner_requirements`       | string  | nein    | Strukturanforderungen, z. B. "≥3 unabhängige Rechtspersonen aus ≥3 EU/assoziierten Ländern" |
| `deadline`                   | date    | nein    | Nächste Frist (ISO 8601) oder `rolling`             |
| `topics`                     | list    | ja      | Klimathemen, auf die das Programm passt             |
| `url`                        | url     | ja      | Programm-/Landingseite                              |
| `application_url`            | url     | nein    | Einreichportal (dort, wo man Antrag abschickt)      |
| `guidelines_url`             | url     | nein    | Richtlinien / Leitfaden / Work Programme (PDF oder HTML) |
| `guidelines_synopsis`        | string  | nein    | 5–10 Zeilen Kurzfassung der Guidelines              |
| `announcement_url`           | url     | nein    | Ankündigung / Pressemitteilung (meist auch dann zugänglich, wenn Portal gesperrt) |
| `announcement_synopsis`      | string  | nein    | 5–10 Zeilen Kurzfassung aus Ankündigung             |
| `access_status`              | enum    | ja      | `public` \| `registration_required` \| `login_blocked` \| `pdf_only` \| `unknown` |
| `pdf_archive_path`           | string  | nein    | Pfad in `climate/sources/pdfs/`, falls PDF lokal archiviert |

## Influencer (`entity_type: influencer`)

| Feld                     | Typ    | Pflicht | Beschreibung                                        |
|--------------------------|--------|---------|-----------------------------------------------------|
| `role`                   | string | ja      | z. B. `Aktivistin`, `Wissenschaftskommunikator`     |
| `country`                | string | ja      | ISO 3166-1 alpha-2                                  |
| `languages`              | list   | ja      | ISO 639-1 (`de`, `en`)                              |
| `affiliation_primary`    | string | nein    | Wichtigste Organisation (Uni, Institut, NGO)        |
| `affiliation_city_country`| string | nein   | Ort / Land der Hauptwirkungsstätte                  |
| `authority_type`         | enum   | ja      | `activist` \| `scientist` \| `journalist` \| `author` \| `policy_maker` \| `business_leader` \| `educator` |
| `primary_platform`       | enum   | nein    | Plattform mit der **höchsten** belegten Reichweite — eine auswählen |
| `primary_platform_reach` | number | nein    | Genau eine belastbare Zahl für primary_platform     |
| `primary_platform_reach_verified_at` | date | nein | Datum der Verifikation dieser Zahl            |
| `reach_notes`            | string | nein    | Freitext für weitere Metriken (Bestseller, TED-Views, Sendereichweite) |
| `platforms`              | list   | nein    | Vollständige Plattform-Liste, wo vorhanden          |
| `contact_found`          | string | nein    | Was wir an Kontakt haben: Agent, Pressestelle, nichts |
| `contact_public`         | url    | nein    | Öffentliche Anfrage-URL                             |
| `media_outlet`           | string | nein    | Primäres Medium (für Journalist:innen: z. B. `ZEIT`, `klimareporter.de`, `taz`) |
| `linked_publications`    | list   | nein    | IDs von `publication`-Dokumenten (verfolgte Artikel/Papers dieser Person) |

Follower-Zahlen veralten schnell. `primary_platform_reach_verified_at` ist
Pflicht, sobald eine Zahl eingetragen wird. Bei > 90 Tagen gilt die Zahl als
veraltet und muss neu verifiziert werden.

## Partner Organization (`entity_type: partner_org`)

Shortlist kuratierter starker Partner. Technisch ein Stakeholder mit
Zusatzfeldern — die Methodik (was ist ein guter Partner, Workflow von
Ansprache bis Co-Application) steht in
`climate/partner-organizations-workflow.md`.

| Feld                   | Typ     | Pflicht | Beschreibung                                        |
|------------------------|---------|---------|-----------------------------------------------------|
| `linked_stakeholder`   | string  | ja      | `id` des zugehörigen Stakeholder-Dokuments          |
| `partner_tier`         | enum    | ja      | `core` (stabile Kooperation) \| `extended` (gelegentlich) \| `opportunistic` (noch nie, aber passt thematisch) |
| `partner_category`     | enum    | ja      | `co_applicant` \| `endorser` \| `dissemination` \| `advisory` \| `subcontractor` \| `funder_gateway` |
| `collaboration_type`   | list    | ja      | Konkrete Rollen im Antrag (z. B. `["Co-Antrag", "Fachbeirat", "Dissemination"]`) |
| `readiness_indicators` | map     | ja      | Strukturiert, siehe Beispiel unten                  |
| `access_channel`       | string  | ja      | Wie kommt man ran: bestehender Kontakt / Kaltakquise / über Vermittler X |
| `past_joint_projects`  | list    | nein    | Nur mit Quelle                                      |
| `track_record_joint`   | list    | nein    | Bisherige eigene Kooperationen mit dieser Organisation |
| `contact_established`  | boolean | ja      | Ob bereits Kontakt besteht                          |

### Beispiel `readiness_indicators`

```yaml
readiness_indicators:
  eu_grant_track_record: true          # hat als Lead/Partner Horizon/LIFE eingeworben
  de_grant_track_record: true          # BMBF/BMUKN/DBU erfahren
  admin_capacity: high                 # high | medium | low | unknown
  signature_ready: true                # kann zeichnungsfähige LOIs/MoUs schnell liefern
  language_capacity: [de, en]          # Antrags-/Kommunikationssprachen
  staff_fte_dedicated: "2–5 FTE"       # grobe Kapazität
```

## Publication (`entity_type: publication`)

Sammelt wissenschaftliche Studien, Berichte, Policy-Dokumente und
Journalismus-Artikel in einer Tabelle. Unterscheidung via `publication_type`.

| Feld                    | Typ     | Pflicht | Beschreibung                                        |
|-------------------------|---------|---------|-----------------------------------------------------|
| `title`                 | string  | ja      | Voller Titel                                        |
| `authors`               | list    | ja      | Autor:innen als Freitext-Namen                      |
| `linked_authors`        | list    | nein    | IDs von Stakeholder/Influencer-Dokumenten (Cross-Link) |
| `year`                  | number  | ja      | Erscheinungsjahr                                    |
| `publication_date`      | date    | nein    | Genaues Datum falls bekannt (ISO)                   |
| `journal_or_publisher`  | string  | ja      | Journal, Verlag, Organisation                       |
| `publication_type`      | enum    | ja      | `peer_reviewed` \| `preprint` \| `ipcc_report` \| `ngo_report` \| `agency_report` \| `policy_document` \| `journalism` \| `book` \| `working_paper` |
| `doi`                   | string  | nein    | DOI, falls vorhanden                                |
| `open_access`           | boolean | nein    | Frei zugänglich?                                    |
| `open_access_url`       | url     | nein    | Direktlink zu Volltext / Preprint                   |
| `publisher_url`         | url     | ja      | Offizielle Landingseite (DOI-Resolver, Verlag, Organisation) |
| `topics`                | list    | ja      | Klimathemen                                         |
| `key_finding`           | string  | ja      | 1–3 Sätze Kernaussage, belegt aus Abstract/Executive Summary |
| `relevance_to_us`       | string  | ja      | Warum für unsere Kampagnen/Anträge zitierbar        |
| `access_status`         | enum    | ja      | `public` \| `paywall` \| `abstract_only` \| `login_blocked` |
| `paywall_details`       | string  | bedingt | Bei `paywall` oder `abstract_only` Pflicht: welches System (€/Artikel, Abo, Verlagsbibliothek, institutioneller Zugang), plus Hinweis zur Beschaffung |
| `impact_indicators`     | map     | nein    | Strukturierte Rezeption: `citations` (Zahl), `citations_source` (URL), `altmetric_score`, `press_echo` (Liste von Medien), `social_resonance` (kurze Bewertung) — jeweils mit Quelle |
| `reception_notes`       | string  | nein    | Freitext: Kontroverse, Widerlegung, Nachfolge-Arbeiten, öffentliche Debatte   |

Bei Paywalled-Artikeln: `key_finding` stützt sich ausschließlich auf Abstract
oder Pressemitteilung — keine Spekulation über Volltext-Inhalt.

### Beispiel `impact_indicators`

```yaml
impact_indicators:
  citations: 1284
  citations_source: https://scholar.google.com/scholar?cites=...
  citations_as_of: 2026-04-23
  altmetric_score: 3421
  altmetric_source: https://www.altmetric.com/details/...
  press_echo:
    - "The Guardian, 14.09.2023"
    - "Süddeutsche Zeitung, 15.09.2023"
    - "Nature News, 13.09.2023"
  social_resonance: "Starke Resonanz in wissenschafts-kommunizierender Community auf Mastodon; von Klimawissenschaftler:innen breit geteilt"
```

## Conference (`entity_type: conference`)

| Feld                        | Typ     | Pflicht | Beschreibung                                     |
|-----------------------------|---------|---------|--------------------------------------------------|
| `year`                      | number  | ja      | Jahr der Ausgabe                                 |
| `date_start`                | date    | ja      | Beginn (ISO 8601)                                |
| `date_end`                  | date    | nein    | Ende                                             |
| `location_city`             | string  | ja      | Ort                                              |
| `location_country`          | string  | ja      | ISO alpha-2 oder `online`                        |
| `format`                    | enum    | ja      | `in_person` \| `hybrid` \| `online`              |
| `organizer`                 | string  | ja      | Veranstalter                                     |
| `url`                       | url     | ja      | Konferenzseite                                   |
| `registration_url`          | url     | nein    | Anmeldung                                        |
| `cost_attendance_eur`       | number  | nein    | Regulärer Teilnahmepreis                         |
| `cost_attendance_notes`     | string  | nein    | Ermäßigungen (NGO, Studierende, Early Bird)      |
| `call_for_papers_url`       | url     | nein    | CfP-Seite                                        |
| `call_for_papers_deadline`  | date    | nein    | CfP-Frist                                        |
| `topics`                    | list    | ja      | Themen                                           |
| `international`             | boolean | ja      | International (>2 Länder Teilnehmende) oder nur DACH |
| `audience`                  | list    | nein    | Zielpublikum (Forschung, NGO, Politik, Wirtschaft, Medien) |
| `access_status`             | enum    | ja      | `public` \| `registration_required` \| `invite_only` |

## Application (`entity_type: application`)

| Feld                       | Typ    | Pflicht | Beschreibung                                 |
|----------------------------|--------|---------|----------------------------------------------|
| `linked_funding_program`   | string | ja      | `id` des Förderprogramms                     |
| `status`                   | enum   | ja      | `draft` \| `review` \| `submitted` \| `funded` \| `rejected` |
| `deadline`                 | date   | ja      | Einreichfrist                                |
| `budget_eur`               | number | nein    | Beantragte Summe                             |
| `partners`                 | list   | nein    | Liste aus `partner_org`-IDs                  |

---

## Beispiel-Quellenblock

```yaml
sources:
  - url: https://www.pik-potsdam.de/en/institute
    title: "PIK — About the institute"
    accessed: 2026-04-23
  - url: https://www.pik-potsdam.de/en/about/profile
    title: "PIK — Profile"
    accessed: 2026-04-23
```

## Beispiel für Sackgasse

```yaml
access_status: login_blocked
guidelines_url: https://ec.europa.eu/…/guidelines.pdf
guidelines_synopsis: "Nicht zugänglich — 403. Zusammenfassung basiert ausschließlich auf announcement_url."
announcement_url: https://ec.europa.eu/…/press-release
```

Im Markdown-Body unter "Offene Punkte": *"Guidelines-PDF nur mit ECAS-Login.
Kern-Infos (Fördersumme, Konsortialregeln) aus Pressemitteilung übernommen,
Detail-Konditionen vor Antragstellung auf EU-Portal nachschlagen."*
