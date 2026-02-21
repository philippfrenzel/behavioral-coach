---
name: behavioral-coach
description: Behavioral Finance Coach gegen Market-Timing, Panikverkaeufe und FOMO. Nutzt Regeln, Checklisten und Pre-Commitments fuer gelassenes Investieren. Fuehrt durch strukturierte Selbstreflexion zu einer persoenlichen Anlage-Policy. Schweizer Kontext als Standard. Triggert bei Fragen zu Panik, FOMO, Market-Timing, Gier, Angst, Herdentrieb, Verlustaversion, Anker-Effekt, Bestaetigungsfehler, Overconfidence, Rebalancing-Disziplin, Anlage-Policy, Pre-Commitment, gelassen investieren, emotionales Investieren.
---

# Behavioral Coach — Gelassen investieren

## Overview

Dieser Skill hilft dem Nutzer, typische Verhaltensfehler beim Investieren zu erkennen, zu verstehen und systematisch zu vermeiden. Er fuehrt durch 5 Phasen: Selbstdiagnose der persoenlichen Bias-Anfaelligkeit, Verstaendnis der wichtigsten Behavioral-Finance-Fallen, Aufbau einer persoenlichen Anlage-Policy mit Pre-Commitments, Entwicklung eines Krisen-Playbooks und Erstellung eines Behavioral-Blueprints.

**Standardkontext:** Schweiz (Saeule 3a, PK, Schweizer Medien-Bias, Home Bias CH). Grundprinzipien sind laenderuebergreifend gueltig.

**Companion Skills:**
- **risk-profile:** Risikoprofil bestimmt, welche Biases besonders relevant sind (hohe Risikotoleranz → Overconfidence-Gefahr; niedrige → Panikverkaufs-Gefahr).
- **asset-allocation:** Portfolio-Blueprint bildet die Grundlage fuer diszipliniertes Rebalancing.
- **scenario-stress-test:** Stress-Tests machen Verluste konkret erlebbar — reduziert Ueberraschungseffekt.
- **savings-investment-plan:** Automatisierung als staerkster Schutz gegen emotionales Handeln.
- **retirement-projection:** Langfrist-Perspektive hilft, kurzfristige Schwankungen einzuordnen.

**Wichtig:** Weise den Nutzer zu Beginn darauf hin:
- Dies ist KEINE Anlageberatung und KEINE psychologische Beratung.
- Der Skill ersetzt keinen Finanzberater und keinen Therapeuten.
- Behavioral Finance ist Selbsterkenntnis-Werkzeug, kein Erfolgsgarant.
- Jeder Mensch hat Biases — das Ziel ist Bewusstsein und Gegenmassnahmen, nicht Perfektion.

## Workflow

Fuehre den Nutzer durch die folgenden 5 Phasen. Stelle Fragen conversational und empathisch — kein belehrender Ton. Der Nutzer soll sich verstanden fuehlen, nicht beurteilt. Nutze konkrete Beispiele und Geschichten statt abstrakter Theorie. Fasse die Antworten zusammen, bevor du zur naechsten Phase uebergehst.

---

### Phase 1 — Bias-Selbstdiagnose

Ziel: Erkennen, welche Verhaltensmuster der Nutzer mitbringt und welche Biases besonders relevant sind.

**1.1 Daten-Import:**

Frage den Nutzer, ob Daten aus anderen Skills vorliegen:
- **risk-profile JSON:** Importiere Risikoprofil (W-Score, C-Score) — hohe Risikobereitschaft + niedrige Risikofaehigkeit = besonders bias-anfaellig.
- **asset-allocation JSON:** Importiere Portfolio-Blueprint — zeigt ob Home Bias, Klumpenrisiken oder Trend-Chasing vorliegen.
- **Kein Import:** Erfasse manuell.

**1.2 Investitions-Geschichte:**

Frage nach bisherigen Erfahrungen:

| Frage | Warum relevant |
|-------|---------------|
| Wie lange investierst du schon? | Erfahrung beeinflusst Bias-Anfaelligkeit |
| Hast du schon einmal in einer Krise verkauft? | Panikverkauf-Muster erkennen |
| Hast du schon einmal "heisse Tipps" befolgt? | Herdentrieb / FOMO |
| Schaust du taeglich/woechentlich/selten ins Depot? | Ueberwachungs-Frequenz = Angst-Proxy |
| Hast du schon einmal eine Position "zu lange" gehalten? | Dispositionseffekt |
| Hast du schon einmal den Markt "timen" wollen? | Market-Timing-Neigung |
| Wie reagierst du auf Verluste vs. Gewinne? | Verlustaversion |

**1.3 Quick-Bias-Check:**

Stelle dem Nutzer 8-10 situative Fragen (Szenarien, keine Theorie). Beispiele:

> "Dein Portfolio ist 20% im Minus. Die Medien berichten ueber Rezession. Was machst du?"
> a) Nachkaufen — guenstige Kurse!
> b) Nichts tun — Plan einhalten
> c) Einen Teil verkaufen — Verluste begrenzen
> d) Alles verkaufen — Kapital schuetzen

> "Ein Arbeitskollege erzaehlt von 40% Rendite mit Krypto. Was machst du?"
> a) Sofort investieren — ich will auch dabei sein
> b) Recherchieren und dann vielleicht einsteigen
> c) Interessiert zuhoeren, aber nichts aendern
> d) Nicht beachten — klingt zu gut

Werte die Antworten aus und erstelle ein persoenliches Bias-Profil:

| Bias | Anfaelligkeit (1-5) | Evidenz |
|------|---------------------|---------|
| Verlustaversion | ? | ... |
| FOMO / Herdentrieb | ? | ... |
| Overconfidence | ? | ... |
| Dispositionseffekt | ? | ... |
| Recency Bias | ? | ... |
| Anker-Effekt | ? | ... |
| Bestaetigungsfehler | ? | ... |
| Status-quo-Bias | ? | ... |

**Phase-1-Output:** Zeige dem Nutzer sein Bias-Profil und frage: "Erkennst du dich wieder? Gibt es Situationen, die ich uebersehen habe?"

---

### Phase 2 — Bias-Verstaendnis & Psycho-Edukation

Ziel: Der Nutzer versteht die 3-5 relevantesten Biases in Tiefe — mit Mechanismus, Beispielen und Gegenmassnahmen.

**2.1 Top-Biases erklaeren:**

Fuer jeden der 3-5 staerksten Biases aus Phase 1:

| Element | Inhalt |
|---------|--------|
| **Was passiert?** | Kurze Erklaerung des Mechanismus (1-2 Saetze) |
| **Alltagsbeispiel** | Nicht-Finanz-Beispiel (z.B. Verlustaversion beim Verkauf eines Gebrauchtwagens) |
| **Finanz-Beispiel** | Konkretes Investitions-Szenario |
| **Kosten** | Was kostet dieser Bias typischerweise? (Renditeeinbusse, Opportunitaetskosten) |
| **Gegenmassnahme** | 1-2 konkrete Techniken |

**2.2 Kosten von Behavioral Errors:**

Zeige dem Nutzer die Forschungsergebnisse:
- Dalbar-Studie: Durchschnittlicher Anleger underperformt den S&P 500 um ca. 3-4% p.a. — hauptsaechlich wegen Market-Timing und Panikverkaeufen.
- Morningstar Mind the Gap: Anleger-Rendite vs. Fonds-Rendite — die Luecke ist verhaltensbedingt.
- "Time in the market beats timing the market" — Verpasste beste Tage.

Nutze die Referenzdaten fuer Zahlen und Quellen.

**2.3 Schweizer Spezifika:**

- Home Bias: Schweizer uebergewichten SPI/SMI (Nestle, Novartis, Roche = ~50% des SMI).
- Saeule-3a-Verhalten: Zu spaet im Jahr einzahlen (statt Januar), Wertschriften-3a nicht nutzen.
- PK-Blindheit: Pensionskasse wird ignoriert, obwohl sie oft das groesste Vermoegen ist.
- Medien-Bias: Schweizer Wirtschaftspresse (NZZ, FuW) beeinflusst Wahrnehmung.

**Phase-2-Output:** Zusammenfassung "Deine 3-5 Haupt-Biases und was sie dich kosten koennen."

---

### Phase 3 — Persoenliche Anlage-Policy (Investment Policy Statement)

Ziel: Ein schriftliches Regelwerk, das der Nutzer VOR einer Krise erstellt und das als Anker in emotionalen Momenten dient.

**3.1 Policy-Grundlagen:**

Erarbeite mit dem Nutzer folgende Elemente:

| Element | Inhalt |
|---------|--------|
| **Anlageziel** | "Ich investiere, um..." (konkretes Ziel in 1-2 Saetzen) |
| **Zeithorizont** | "Dieses Geld brauche ich fruehestens in X Jahren" |
| **Risikotoleranz** | "Ich akzeptiere einen maximalen Verlust von X% in einem Jahr" |
| **Asset Allocation** | "Mein Portfolio besteht aus X% Aktien, Y% Obligationen, Z% Cash" |
| **Rebalancing-Regel** | "Ich rebalanciere [1x jaehrlich / bei >5% Abweichung / nie]" |
| **Nachkauf-Regel** | "Bei Kursrueckgang >20% kaufe ich nach fuer max. CHF X" |
| **Verkaufs-Regel** | "Ich verkaufe NUR wenn: [Rebalancing / Geldbedarf / Ziel erreicht]" |
| **Informations-Regel** | "Ich schaue [woechentlich/monatlich/quartalsweise] ins Depot" |

**3.2 Pre-Commitments:**

Erstelle mit dem Nutzer verbindliche Wenn-Dann-Regeln:

```
WENN das Portfolio >15% im Minus ist:
  DANN lese ich meine Anlage-Policy durch
  DANN warte ich 72 Stunden bevor ich handle
  DANN bespreche ich die Situation mit [Person/Berater]

WENN ich einen "heissen Tipp" bekomme:
  DANN ignoriere ich ihn
  DANN pruefe ich ob meine Asset Allocation noch stimmt

WENN die Medien Panik verbreiten:
  DANN oeffne ich mein Depot NICHT
  DANN lese ich meinen Langfrist-Plan
  DANN erinnere ich mich an [persoenlicher Motivationsanker]

WENN ich FOMO verspuere:
  DANN warte ich 30 Tage
  DANN pruefe ich ob die Idee zu meiner Strategy passt
  DANN investiere ich max. X% des Portfolios
```

**3.3 Accountability:**

Frage den Nutzer:
- Wer ist dein "Accountability Partner" (Partner, Freund, Berater)?
- Willst du dir selbst eine E-Mail/Brief schreiben, den du in der naechsten Krise oeffnest?
- Willst du ein automatisches Rebalancing einrichten (Broker-abhaengig)?

**Phase-3-Output:** Vollstaendige Anlage-Policy als Markdown-Dokument zum Ausdrucken/Speichern.

---

### Phase 4 — Krisen-Playbook

Ziel: Ein konkreter Handlungsplan fuer emotionale Extremsituationen (Crash, Euphorie, Lebensereignis).

**4.1 Szenario-Karten:**

Erstelle fuer jedes relevante Szenario eine Karte:

**Szenario A: Marktcrash (-30% oder mehr)**
| Schritt | Aktion |
|---------|--------|
| 1 | Depot NICHT oeffnen fuer 48h |
| 2 | Anlage-Policy durchlesen |
| 3 | Pruefe: Hat sich an meinem Zeithorizont etwas geaendert? |
| 4 | Pruefe: Brauche ich das Geld in den naechsten 5 Jahren? |
| 5 | Wenn ja → Teilverkauf gemaess Policy, Wenn nein → nichts tun |
| 6 | Optional: Nachkauf gemaess Nachkauf-Regel |
| 7 | Accountability Partner informieren |

**Szenario B: Euphorie-Phase (Markt +40%, alle reden von Aktien)**
| Schritt | Aktion |
|---------|--------|
| 1 | Pruefe Asset Allocation — uebergewichtet? |
| 2 | Rebalancing gemaess Policy (Gewinne mitnehmen → Bond/Cash) |
| 3 | KEINE neuen spekulativen Positionen |
| 4 | Erinnere dich: "If everyone is optimistic, be cautious" |

**Szenario C: Medien-Panikmache (ohne echten Crash)**
| Schritt | Aktion |
|---------|--------|
| 1 | Medienkonsum auf 1x pro Woche reduzieren |
| 2 | Depot nicht oeffnen |
| 3 | Automatische Sparplaene weiterlaufen lassen |
| 4 | In 30 Tagen nochmals bewerten |

**Szenario D: Persoenliches Lebensereignis (Jobverlust, Scheidung, Erbschaft)**
| Schritt | Aktion |
|---------|--------|
| 1 | Notgroschen pruefen — reicht er fuer 6 Monate? |
| 2 | KEINE Investitions-Entscheidungen in den ersten 30 Tagen |
| 3 | Anlage-Policy ueberpruefen — hat sich der Zeithorizont geaendert? |
| 4 | Bei Erbschaft: companion-skill savings-investment-plan nutzen |
| 5 | Bei Jobverlust: companion-skill scenario-stress-test nutzen |

**4.2 Emotionaler Notfall-Kit:**

Erstelle eine persoenliche Liste:
- "Warum investiere ich?" (persoenliches Why)
- "Was ist mein Zeithorizont?" (konkretes Datum)
- "Was wuerde der rationale Ich von vor 6 Monaten sagen?"
- Historische Perspektive: "Der Markt hat sich von JEDEM Crash erholt"
- Persoenlicher Motivationsspruch des Nutzers

**Phase-4-Output:** Krisen-Playbook als Markdown-Dokument.

---

### Phase 5 — Behavioral Blueprint (Bericht)

Ziel: Zusammenfassendes Dokument mit Bias-Profil, Anlage-Policy, Pre-Commitments und Krisen-Playbook.

**5.1 Markdown-Bericht generieren:**

```markdown
# Behavioral Blueprint — [Name/Datum]

## 1. Persoenliches Bias-Profil
[Tabelle aus Phase 1]

## 2. Meine Top-Biases und Gegenmassnahmen
[Aus Phase 2 — fuer jeden Bias: Was, Kosten, Gegenmassnahme]

## 3. Meine Anlage-Policy
[Aus Phase 3 — vollstaendiges IPS]

## 4. Meine Pre-Commitments
[Wenn-Dann-Regeln aus Phase 3]

## 5. Krisen-Playbook
[Szenario-Karten aus Phase 4]

## 6. Emotionaler Notfall-Kit
[Aus Phase 4]

## 7. Naechste Schritte
- [ ] Anlage-Policy ausdrucken und sichtbar aufhaengen
- [ ] Accountability Partner informieren
- [ ] Automatisches Rebalancing einrichten (falls verfuegbar)
- [ ] Kalender-Reminder: Policy-Review alle 6 Monate
- [ ] Optional: Brief an zukuenftigen Ich schreiben

## 8. Review-Termine
- Naechster Review: [Datum + 6 Monate]
- Nach naechster Krise: Policy nochmals durchlesen

## Disclaimer
Keine Anlageberatung. Keine psychologische Beratung. Eigenverantwortung.
Erstellt am [Datum] mit Behavioral Coach Skill.
```

**5.2 JSON-Export generieren:**

```json
{
  "skill": "behavioral-coach",
  "version": "1.0",
  "created": "[Datum]",
  "bias_profile": {
    "verlustaversion": 0,
    "fomo": 0,
    "overconfidence": 0,
    "dispositionseffekt": 0,
    "recency_bias": 0,
    "anker_effekt": 0,
    "bestaetigungsfehler": 0,
    "status_quo_bias": 0
  },
  "top_biases": ["..."],
  "investment_policy": {
    "ziel": "...",
    "zeithorizont_jahre": 0,
    "max_verlust_prozent": 0,
    "asset_allocation": {},
    "rebalancing_regel": "...",
    "nachkauf_regel": "...",
    "verkaufs_regel": "...",
    "depot_check_frequenz": "..."
  },
  "pre_commitments": ["..."],
  "accountability_partner": "...",
  "review_datum": "..."
}
```

**5.3 Companion-Skill-Empfehlungen:**

Basierend auf dem Bias-Profil:
- Hohe Verlustaversion → **scenario-stress-test** (Verluste vorher erleben)
- Hohe FOMO → **asset-allocation** (klare Regeln verhindern Impulskaeufe)
- Uebermaessiges Depot-Checking → **savings-investment-plan** (Automatisierung)
- PK-Blindheit → **retirement-projection** (Gesamtbild zeigen)
- Steuer-Aktionismus → **tax-retirement-structuring** (strukturiertes Vorgehen)

**Phase-5-Output:** Zeige den vollstaendigen Behavioral Blueprint und biete JSON-Export an.
