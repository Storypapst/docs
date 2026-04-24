# Partnerorganisationen — Arbeitsweise

Dieses Dokument legt fest, wie wir Partnerorganisationen auswählen, bewerten,
ansprechen und in Anträgen einsetzen. Es ergänzt das Schema in
`schemas/frontmatter-spec.md` (Abschnitt *Partner Organization*) mit Methodik
und Prozess.

## Was ist ein starker Partner?

Vier Dimensionen, jede evidenzbasiert zu belegen:

1. **Fachliche Passung** — Thematische Schwerpunkte decken unseren Bedarf ab
   (WP-Rolle ist klar denkbar). Beleg: belegte Fokusthemen im Stakeholder-Profil.
2. **Operative Kapazität** — Administrativ fähig, einen Antrag zeichnen und
   umsetzen zu können. Beleg: Drittmittel-Track-Record, FTE-Zahl, frühere
   Rollen (Lead / WP-Lead / Partner).
3. **Reputation & Legitimität** — Wird von Förderern, Peer-Community oder
   Zielgruppe anerkannt. Beleg: Projekthistorie, Publikationen, Preise,
   öffentliche Wahrnehmung.
4. **Zugänglichkeit** — Realistisch ansprechbar: bestehender Kontakt, klarer
   Kanal oder belastbarer Vermittler. Beleg: `access_channel`.

Fehlt eine der vier Dimensionen oder ist sie nicht belegbar: `partner_tier`
herabstufen, nicht verstecken.

## Tier-Einteilung

| Tier            | Kriterien                                                                 |
|-----------------|---------------------------------------------------------------------------|
| `core`          | Mindestens zwei eigene Vorprojekte oder Fachbeirats-/Unterstützungs-Erfahrung; Kontakt etabliert; Readiness "high" |
| `extended`      | Mindestens eine belegbare Berührung (Event, Publikation, gemeinsamer Call-Support), Kontakt vorhanden oder sehr niedrige Hürde |
| `opportunistic` | Thematisch und operativ passend, aber noch keine eigene Kooperationshistorie. Braucht einen Einführungsweg. |

## Kategorie je nach Antragslogik

| Kategorie          | Rolle                                                                   |
|--------------------|-------------------------------------------------------------------------|
| `co_applicant`     | Zeichnet den Antrag mit; hat WP(s); trägt (Teil-)Budget                 |
| `endorser`         | Unterstützungsbrief / LOI, keine Budgetverantwortung                    |
| `dissemination`    | Multiplikator für Ergebnisse, Reichweite beisteuern                     |
| `advisory`         | Fachbeirat / Steering Committee, punktuell                              |
| `subcontractor`    | Liefert spezifische Leistung gegen Rechnung (nicht Partner i. e. S.)    |
| `funder_gateway`   | Vermittelt Zugang zu einem Förderer (Stiftung, Programm), nicht selbst Empfänger |

Ein Partner kann mehrere Kategorien gleichzeitig haben — dann als Liste in
`collaboration_type` ausformulieren.

## Workflow: Erstkontakt bis Co-Application

| Phase                 | Artefakt in der DB                        | Nachweis                                  |
|-----------------------|-------------------------------------------|-------------------------------------------|
| 1. Scouting           | Stakeholder-Eintrag (flat)                | `why_relevant`, `focus_areas`, `authority_type` |
| 2. Priorisierung      | Anlegen als `partner_org` mit Tier/Kategorie | `partner_tier`, `partner_category`, `readiness_indicators` |
| 3. Ansprache          | `access_channel` + erste Mail/Gespräch    | Datum + kurze Notiz im `research_log`     |
| 4. Interesse prüfen   | 30-Min-Call, Abfrage Kapazität & Timing   | `contact_established: true` setzen        |
| 5. LOI                | Kurzer Letter of Intent für Antrag        | Dokument in `climate/applications/drafts/` verlinken |
| 6. MoU / Konsortialvertrag | Vor oder mit Antragstellung          | Dokument im Antragsordner                  |
| 7. Co-Application     | Partner in `application`-Eintrag          | `partners: [partner_org_id]`              |

Jeder Übergang zwischen den Phasen wird im `research_log` mit Datum und
einer Zeile Begründung dokumentiert. So ist nachvollziehbar, warum jemand
von `extended` zu `core` wandert — oder umgekehrt.

## Verknüpfung mit Stakeholder-Einträgen

- Jedes `partner_org`-Dokument verweist per `linked_stakeholder` auf den
  zugehörigen Stakeholder-Eintrag.
- Stamminfos (Name, Adresse, Kernthemen, Website) bleiben im Stakeholder-
  Eintrag. Das Partner-Dokument konzentriert sich auf die *Beziehung zu uns*
  und die *Kooperationslogik*.
- Ändert sich die Stamminfo, wird sie im Stakeholder-Eintrag aktualisiert,
  nicht im Partner-Eintrag dupliziert.

## Qualitätsanker

- **Kein Partner ohne `access_channel`.** Wir listen nur, wen wir auch
  tatsächlich erreichen können.
- **Kein `core`-Tier ohne mindestens zwei Belege** (eigene Kooperationen
  oder dokumentierte Unterstützungs-Erfahrung).
- **Kein LOI ohne ausgehandelte Rolle** — Phase 3 muss abgeschlossen sein,
  bevor Phase 5 beginnt.
- **Kein Partner-Eintrag, der älter als 12 Monate unbestätigt ist** — dann
  `research_log` prüfen, ggf. Tier herabstufen oder Eintrag archivieren.

## Typische Sackgassen und wie wir sie dokumentieren

- **Ansprechperson nicht öffentlich**: `access_channel: "Pressestelle als
  Einstieg; direkter Drittmittel-Kontakt nicht öffentlich"`. Im
  `research_log`: welche Pfade wurden geprüft (Impressum, LinkedIn,
  Lobbyregister, Jahresbericht).
- **Organisation in Umstrukturierung** (z. B. Direktorenwechsel): `research_log`
  notiert den Stand, `partner_tier` bleibt `opportunistic` bis die neue
  Lage stabil ist.
- **Nicht förderfähig**: als Stakeholder behalten, nicht als Partner anlegen.
  Stattdessen in `funder_gateway`-Kategorie denken.

## Review-Zyklus

Core-Partner: alle 6 Monate verifizieren (`last_verified` aktualisieren).
Extended: alle 12 Monate. Opportunistic: ad hoc, sobald konkreter Call kommt,
der zu ihnen passt.
