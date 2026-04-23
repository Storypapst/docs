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

---

## Gemeinsame Felder (alle Entitäten)

| Feld            | Typ        | Pflicht | Beschreibung                                       |
|-----------------|------------|---------|----------------------------------------------------|
| `id`            | string     | ja      | Slug, eindeutig, kebab-case (z. B. `pik-potsdam`)  |
| `entity_type`   | enum       | ja      | `stakeholder` \| `funding_program` \| `influencer` \| `partner_org` \| `application` |
| `name`          | string     | ja      | Offizieller Name                                   |
| `last_verified` | date       | ja      | ISO 8601 (YYYY-MM-DD)                              |
| `sources`       | list       | ja      | Liste aus `{url, title, accessed}`                 |
| `tags`          | list       | nein    | Freie Tags für Kategorisierung und Filter          |

## Stakeholder (`entity_type: stakeholder`)

| Feld                 | Typ    | Pflicht | Beschreibung                                               |
|----------------------|--------|---------|------------------------------------------------------------|
| `stakeholder_type`   | enum   | ja      | `ngo` \| `research` \| `foundation` \| `gov_agency` \| `company` \| `think_tank` \| `media` \| `network` |
| `country`            | string | ja      | ISO 3166-1 alpha-2 (z. B. `DE`) oder `EU`, `INT`           |
| `website`            | url    | ja      | Offizielle Website                                         |
| `focus_areas`        | list   | ja      | z. B. `["Klimapolitik", "Energiewende"]`                   |
| `key_people`         | list   | nein    | Namen + Rolle (nur mit Quelle!)                            |
| `partner_potential`  | enum   | nein    | `high` \| `medium` \| `low` \| `unknown`                   |
| `funding_role`       | enum   | nein    | `funder` \| `grantee` \| `both` \| `none` \| `unknown`     |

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
| `deadline`                   | date    | nein    | Nächste Frist (ISO 8601) oder `rolling`             |
| `topics`                     | list    | ja      | Klimathemen, auf die das Programm passt             |
| `url`                        | url     | ja      | Programmseite                                       |

## Influencer (`entity_type: influencer`)

| Feld                 | Typ    | Pflicht | Beschreibung                                        |
|----------------------|--------|---------|-----------------------------------------------------|
| `role`               | string | ja      | z. B. `Aktivistin`, `Wissenschaftskommunikator`     |
| `country`            | string | ja      | ISO 3166-1 alpha-2                                  |
| `languages`          | list   | ja      | ISO 639-1 (`de`, `en`)                              |
| `platforms`          | list   | ja      | Liste aus `{platform, handle, followers, url, followers_verified_at}` |
| `affiliations`       | list   | nein    | Organisationen (nur mit Quelle)                     |
| `contact_public`     | url    | nein    | Öffentliche Anfrage-URL (Management, Pressekontakt) |
| `reach_tier`         | enum   | nein    | `mass` (>1M) \| `mid` (100k–1M) \| `niche` (<100k)  |

Follower-Zahlen veralten sehr schnell. Deshalb pro Plattform ein eigenes
`followers_verified_at`-Datum. Wenn > 90 Tage alt, nicht mehr zitieren,
sondern neu verifizieren.

## Partner Organization (`entity_type: partner_org`)

Shortlist kuratierter starker Partner. Technisch ein Stakeholder mit
Zusatzfeldern:

| Feld                   | Typ    | Pflicht | Beschreibung                                        |
|------------------------|--------|---------|-----------------------------------------------------|
| `linked_stakeholder`   | string | ja      | `id` des zugehörigen Stakeholder-Dokuments          |
| `collaboration_type`   | list   | ja      | z. B. `["Co-Antrag", "Fachbeirat", "Dissemination"]`|
| `past_joint_projects`  | list   | nein    | Nur mit Quelle                                      |
| `contact_established`  | boolean| ja      | Ob bereits Kontakt besteht                          |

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
