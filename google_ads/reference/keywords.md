# Google Ads Keywords - Vollständiger Guide

Diese Datei erklärt positive Keywords und negative Keywords in Google Ads. Beide funktionieren unterschiedlich - die Unterschiede sind kritisch zu verstehen.

## Inhaltsverzeichnis

1. [Grundlagen & Normalisierung](#grundlagen--normalisierung)
2. [Positive Keywords (Match Types)](#positive-keywords-match-types)
3. [Negative Keywords (Match Types)](#negative-keywords-match-types)
4. [Kritische Unterschiede](#kritische-unterschiede-zwischen-positiven-und-negativen-keywords)
5. [Sonderzeichen in Keywords](#sonderzeichen-in-keywords)
6. [Best Practices & Workflows](#best-practices--workflows)
7. [GAQL-Queries](#gaql-queries-für-keywords)

---

## Grundlagen & Normalisierung

### Kleinschreibung
| Regel | Erklärung | Beispiel |
|-------|-----------|----------|
| **Alle Keywords in Kleinschreibung** | Groß-/Kleinschreibung hat keinen Einfluss auf Matching, sorgt für Konsistenz | `Laufschuhe` → `laufschuhe` |
| **Match Type unabhängig** | Gilt für positive und negative Keywords | `"Laufschuhe"` → `"laufschuhe"` |

---

## Positive Keywords (Match Types)

Positive Keywords bestimmen, wann Ihre Anzeigen **ausgeliefert werden** sollen. Google Ads unterstützt drei Match Types, die von weit (Broad) bis eng (Exact) reichen.

### Übersicht der Match Types

| Match Type | Syntax | Deutsch | Funktionsweise | Beispiel Keyword | Suchanfragen die matchen |
|------------|--------|---------|----------------|------------------|--------------------------|
| **Broad Match** | `laufschuhe` | Weitgehend passend | Anzeige bei verwandten Begriffen, Synonymen, ähnlichen Varianten (Reihenfolge egal) | `laufschuhe` | ✅ "rote schuhe zum laufen"<br>✅ "jogging schuhe damen"<br>✅ "laufschuhe test"<br>✅ "sportschuhe für joggen" |
| **Phrase Match** | `"laufschuhe kaufen"` | Passende Wortgruppe | Exakte Wortgruppe (Reihenfolge wichtig) mit weiteren Wörtern davor/danach möglich | `"laufschuhe kaufen"` | ✅ "günstig laufschuhe kaufen"<br>✅ "laufschuhe kaufen online"<br>✅ "laufschuhe kaufen damen"<br>❌ "kaufen laufschuhe" (Reihenfolge falsch) |
| **Exact Match** | `[laufschuhe kaufen]` | Genau passend | Nur exakte Suchanfrage oder sehr nahe Varianten (Singular/Plural, Rechtschreibfehler) | `[laufschuhe kaufen]` | ✅ "laufschuhe kaufen"<br>✅ "lauf schuhe kaufen" (Trennung OK)<br>❌ "laufschuhe kaufen online" (zusätzliches Wort) |

### Close Variants bei positiven Keywords

| Feature | Erklärung | Beispiel |
|---------|-----------|----------|
| **Synonyme** | Google erkennt Synonyme automatisch | `laufschuhe` matcht auch "sportschuhe" |
| **Rechtschreibfehler** | Häufige Tippfehler werden berücksichtigt | `laufschuhe` matcht auch "laufschue" |
| **Singular/Plural** | Varianten werden automatisch erkannt | `laufschuh` matcht auch "laufschuhe" |
| **Ähnliche Varianten** | Google erweitert auf themenverwandte Begriffe | `laufschuhe` kann auch "jogging schuhe" matchen |

**⚠️ WICHTIG**: Diese Close Variants gelten **NUR für positive Keywords**, **NICHT für negative Keywords**!

---

## Negative Keywords (Match Types)

Negative Keywords bestimmen, wann Ihre Anzeigen **NICHT ausgeliefert werden** sollen. Die Match Types verhalten sich anders als bei positiven Keywords.

### ⚠️ KRITISCH: Keine Close Variants bei negativen Keywords

| Regel | Erklärung | Beispiel |
|-------|-----------|----------|
| **KEINE Synonyme** | Negative Keywords blockieren keine Synonyme | `schuhe` blockiert **NICHT** "schuh" oder "footwear" |
| **KEINE Rechtschreibfehler** | Häufige Tippfehler werden nicht blockiert | `laufschuhe` blockiert **NICHT** "laufschue" |
| **KEINE Singular/Plural** | Varianten müssen separat hinzugefügt werden | `schuh` blockiert **NICHT** "schuhe" |
| **KEINE ähnlichen Varianten** | Nur exakte oder nach Match Type definierte Blockierungen | `laufschuhe` blockiert **NICHT** "jogging schuhe" |

**➡️ Fazit**: Für vollständigen Ausschluss müssen Singular, Plural und Varianten separat als negative Keywords hinzugefügt werden.

### Übersicht der Match Types für negative Keywords

| Match Type | Syntax | Blockiert | Beispiel "running shoes" | Suchanfragen die blockiert werden | Suchanfragen die durchlaufen |
|------------|--------|-----------|-------------------------|----------------------------------|------------------------------|
| **Broad Match** | `running shoes` | Alle Suchanfragen mit **allen Wörtern** des negativen Keywords (Reihenfolge egal) | `running shoes` | ✅ "shoes running"<br>✅ "blue running shoes"<br>✅ "running shoes sale" | ❌ "running gear" (fehlt "shoes")<br>❌ "shoes" (fehlt "running")<br>❌ "running sneakers" (anders Wort) |
| **Phrase Match** | `"running shoes"` | Exakte Phrase (Reihenfolge wichtig) + zusätzliche Wörter davor/danach sind OK | `"running shoes"` | ✅ "cheap running shoes"<br>✅ "running shoes sale"<br>✅ "where to buy running shoes" | ❌ "shoes running" (Reihenfolge falsch)<br>❌ "running sneakers" (anders Wort)<br>❌ "shoes for running" (andere Wortstellung) |
| **Exact Match** | `[running shoes]` | **NUR** die exakte Suchanfrage (ohne zusätzliche Wörter) | `[running shoes]` | ✅ "running shoes" | ❌ "running shoes sale"<br>❌ "cheap running shoes"<br>❌ "running shoes online" |

### Vergleich: Broad Match bei positiven vs. negativen Keywords

| Aspekt | Positive Keywords (Broad) | Negative Keywords (Broad) |
|--------|---------------------------|---------------------------|
| **Matching** | Verwandte Begriffe, Synonyme, Varianten | **NUR wenn alle Wörter vorhanden sind** |
| **Reihenfolge** | Egal | Egal (aber alle Wörter müssen da sein) |
| **Reichweite** | Sehr breit | Restriktiv (nur wenn kompletter Begriff vorhanden) |

**Beispiel für den Unterschied:**

| Keyword | Positive Broad Match | Negative Broad Match |
|---------|----------------------|---------------------|
| `schuhe kaufen` | Matcht: "schuhe", "kauf", "schuhgeschäft", "schuhe online" | Blockiert **NUR** wenn **beide** Wörter da sind: "schuhe kaufen", "kaufen schuhe" |

---

## Kritische Unterschiede zwischen positiven und negativen Keywords

### Zusammenfassung der Unterschiede

| Feature | Positive Keywords | Negative Keywords |
|---------|-------------------|-------------------|
| **Close Variants** | ✅ Ja - Synonyme, Rechtschreibfehler, Singular/Plural werden automatisch erkannt | ❌ **NEIN** - Keine automatische Erweiterung |
| **Broad Match Verhalten** | Sehr breit - verwandte Begriffe, Synonyme | Restriktiv - **nur wenn alle Wörter vorhanden** |
| **Phrase Match Verhalten** | Phrase in exakter Reihenfolge + Wörter davor/danach | Phrase in exakter Reihenfolge + Wörter davor/danach |
| **Exact Match Verhalten** | Exakt + nahe Varianten (Singular/Plural, Tippfehler) | **NUR exakt** - keine Varianten |
| **Match Type Priorität** | Google priorisiert: Exact > Phrase > Broad | Alle Match Types werden gleichzeitig geprüft |

### Entscheidungsmatrix für negative Keywords

| Situation | Empfohlener Match Type | Begründung | Beispiel |
|-----------|------------------------|------------|----------|
| Wettbewerber-Marken | **Broad** | Blockiert alle Varianten und Kombinationen | `konkurrenz marke` → blockiert alle Varianten |
| Generische Einzelbegriffe | **Exact** | Präzise Blockierung ohne ungewollte Effekte | `[schwimmunterricht]` → blockiert nur "schwimmunterricht", nicht "schwimmunterricht kassel" |
| Problematische Phrasen | **Phrase** | Balance zwischen Blockierung und relevantem Traffic | `"unter 10 euro"` → blockiert diese Phrase in verschiedenen Kontexten |
| Komplett irrelevante Themen | **Broad** | Maximale Blockierung | `job` → blockiert alles mit "job" |
| Spezifische Anfragen | **Exact** | Nur diese eine Suchanfrage | `[anleitung pdf download]` → blockiert nur exakt diese Anfrage |

**⚠️ WICHTIG**: Bei negativen Keywords gilt: **Im Zweifel lieber Exact/Phrase als Broad**, da Broad Match zu viele Blockierungen verursachen kann.

---

## Sonderzeichen in Keywords

### Unterstützte Sonderzeichen

Diese Sonderzeichen werden in Keywords (positiv und negativ) **erkannt und unterschieden**:

| Zeichen | Name | Beispiel | Verhalten |
|---------|------|----------|-----------|
| `&` | Ampersand | `H&M` | Unterscheidet sich von "H and M" |
| `á`, `é`, `í`, etc. | Akzente | `café` | Unterscheidet sich von "cafe" |
| `'` | Apostroph | `d'où` | Wird erkannt |
| `*` | Asterisk | `C++` | Als normales Zeichen behandelt |

**Hinweis**: Keywords mit Akzentzeichen werden als separate Keywords behandelt. `cafe` und `café` sind unterschiedliche Keywords.

### Ignorierte Sonderzeichen

Diese Zeichen werden in Keywords **ignoriert** (nicht in die Matching-Logik einbezogen):

| Zeichen | Beispiel | Verhalten |
|---------|-----------|-----------|
| `.` (Punkt) | `hauptstr.` | Wird wie "hauptstr" behandelt |
| `+` (Plus) | `blau+auto` | Meist ignoriert (außer am Ende wie bei "C++") |
| `OR`, `AND` | `laufschuhe OR sneakers` | Operatoren werden ignoriert, nur das Keyword wird verwendet |

### Ungültige Sonderzeichen

Diese Zeichen **können nicht** in Keywords verwendet werden (Fehlermeldung):

| Zeichen | Beschreibung |
|---------|--------------|
| `,` | Komma |
| `!` | Ausrufezeichen |
| `@` | At-Zeichen |
| `%` | Prozentzeichen |
| `^` | Caret |
| `()` | Klammern |
| `=` | Gleichheitszeichen |
| `{}` | Geschweifte Klammern |
| `;` | Semikolon |
| `~` | Tilde |
| `` ` `` | Gravis |
| `<>` | Spitze Klammern |
| `?` | Fragezeichen |
| `\` | Backslash |
| `\|` | Senkrechter Strich |

### Besonderheiten

| Operator/Zeichen | Verhalten |
|------------------|-----------|
| `site:` | Wird aus Keywords entfernt. `site:example.com schuhe` wird zu `schuhe` |
| `-` (Minus am Anfang) | Wird in negativen Keywords ignoriert. `-schuhe` wird zu `schuhe` |
| Suchoperatoren (`OR`, `AND`) | Werden ignoriert, nur das Keyword selbst wird verwendet |

---

## Best Practices & Workflows

### Hierarchie für negative Keywords

| Ebene | Verwendungszweck | Beispiel | Empfehlung |
|-------|------------------|----------|------------|
| **Account-Level** | Universelle Ausschlüsse (über Shared Sets) | "kostenlos", "gratis", "anleitung" | Basis-Liste für alle Kampagnen |
| **Campaign-Level** | Kampagnen-spezifische Ausschlüsse | Wettbewerber-Marken, Budget-Schutz | Für spezifische Kampagnen |
| **Ad Group-Level** | Nur wenn absolut nötig | Sehr spezifische Ausschlüsse | Sparsam verwenden |

### Standard-Listen für negative Keywords

#### Account-Level (Universal) - Broad Match
```
kostenlos
gratis
anleitung
tutorial
selber machen
diy
crack
torrent
illegal
job
karriere
stellenangebot
ausbildung
praktikum
```

#### Campaign-Level (Marken-Schutz) - Broad Match
```
konkurrenz marke 1
konkurrenz marke 2
konkurrenz marke 3
```

#### Campaign-Level (Budget-Schutz) - Phrase Match
```
"unter 10 euro"
"billig kaufen"
"günstigste preise"
"kostenlos download"
```

### Workflow: Neue negative Keywords identifizieren

#### Schritt 1: Analyse - Non-Converting Search Terms

```sql
-- Non-Converting Search Terms identifizieren
SELECT   
  search_term_view.search_term,  
  SUM(metrics.cost_micros) / 1000000 as cost_eur,  
  SUM(metrics.clicks) as clicks,
  SUM(metrics.conversions) as conversions
FROM search_term_view  
WHERE segments.date DURING LAST_30_DAYS  
  AND metrics.conversions = 0  
  AND metrics.cost_micros > 1000000  -- > 1 EUR
GROUP BY 1  
ORDER BY 2 DESC
```

#### Schritt 2: Kategorisierung nach Match Type

| Kategorie | Match Type | Kriterium |
|-----------|------------|-----------|
| **Offensichtlich irrelevant** | Broad | Komplett falsches Thema |
| **Teilweise relevant** | Phrase | Problem liegt in spezifischer Wortgruppe |
| **Spezifische Ausschlüsse** | Exact | Nur eine bestimmte Suchanfrage soll blockiert werden |

#### Schritt 3: Duplikat-Check vor Implementierung

**Warum wichtig**: Broad Match negative Keywords können Phrase/Exact Match Negative überflüssig machen.

**Beispiel**:
- Negative Broad Match `schuhe` macht Negative Phrase Match `"billige schuhe"` überflüssig
- Negative Broad Match `laufschuhe` macht Negative Exact Match `[laufschuhe]` überflüssig

#### Schritt 4: Impact-Check vor Implementierung

```sql
-- Prüfe potenzielle Impression-Verluste vor Hinzufügen
-- Für BROAD und PHRASE MATCH:
SELECT 
  search_term_view.search_term,
  SUM(metrics.impressions) as impressions
FROM search_term_view
WHERE search_term_view.search_term LIKE '%[NEGATIVE_KEYWORD]%'
  AND segments.date DURING LAST_30_DAYS
GROUP BY 1

-- Für EXACT MATCH:
SELECT 
  search_term_view.search_term,
  SUM(metrics.impressions) as impressions
FROM search_term_view
WHERE search_term_view.search_term = '[NEGATIVE_KEYWORD]'
  AND segments.date DURING LAST_30_DAYS
GROUP BY 1
```

#### Schritt 5: Implementation

1. **In Shared Set gruppieren** (für Account-Level)
2. **Kampagnen zuweisen**
3. **Performance monitoren** (1-2 Wochen nach Implementation)

### Best Practices für positive Keywords

| Match Type | Verwendung | Best Practice | Wichtige Hinweise |
|------------|------------|---------------|-------------------|
| **Broad Match** | Reichweite | ✅ Mit Smart Bidding<br>✅ Mit Conversion-Tracking<br>✅ Regelmäßig Search Terms prüfen<br>✅ Negative Keywords nutzen | **⚠️ Mit Vorsicht einsetzen:** Broad Match führt zu sehr breiter Auslieferung. Regelmäßig Search Terms analysieren und negative Keywords hinzufügen, um irrelevanten Traffic zu vermeiden. |
| **Phrase Match** | Gezielte Steuerung | ✅ Wenn Wortgruppe wichtig ist<br>✅ Für Brand-Protection<br>✅ Balance zwischen Reichweite und Kontrolle | **Ideal für:** Relevante Wortgruppen, bei denen die Reihenfolge der Wörter wichtig ist. Beispiel: `"laufschuhe kaufen"` statt "kaufen laufschuhe". |
| **Exact Match** | Maximale Kontrolle | ✅ Für High-Converting Terms<br>✅ Wenn Budget limitiert<br>✅ Für spezifische Angebote | **Ideal für:** Maximale Kontrolle und hohe Relevanz. Exakt Match erfasst auch sehr nahe Varianten (Singular/Plural, Rechtschreibfehler), ist aber deutlich restriktiver als Phrase Match. |

#### Strategische Empfehlungen für Match Types

1. **Broad Match für Reichweite (mit Negatives absichern)**
   - Verwenden Sie Broad Match, wenn Sie maximale Reichweite benötigen
   - **WICHTIG**: Immer mit negativen Keywords absichern
   - Regelmäßig Search Terms Reports analysieren
   - Besonders effektiv in Kombination mit Smart Bidding

2. **Phrase Match für relevante Wortgruppen**
   - Wenn die Wortgruppe entscheidend ist (z.B. Brand + Action)
   - Balance zwischen Reichweite und Kontrolle
   - Beispiel: `"vans schuhe"` stellt sicher, dass "vans" und "schuhe" gemeinsam auftreten

3. **Exact Match für maximale Präzision**
   - Für High-Converting Terms mit bekanntem Suchvolumen
   - Wenn Budget limitiert ist
   - Für sehr spezifische Angebote oder Produkte

#### Regelmäßige Optimierung

**⚠️ WICHTIG**: Keyword-Listen sind nicht statisch - sie müssen regelmäßig optimiert werden.

| Aufgabe | Häufigkeit | Methode |
|---------|------------|---------|
| **Search Terms auswerten** | Wöchentlich | Search Terms Report analysieren, neue negative Keywords identifizieren |
| **Keyword-Listen optimieren** | Monatlich | Performance analysieren, schlecht performende Keywords pausieren oder entfernen |
| **Match Type anpassen** | Bei Bedarf | Broad → Phrase/Exact wenn zu viel irrelevant Traffic, Exact → Phrase wenn zu wenig Reichweite |
| **Negative Keywords erweitern** | Kontinuierlich | Basierend auf Search Terms Reports |

---

## GAQL-Queries für Keywords

### Positive Keywords abfragen

#### Alle Keywords einer Ad Group
```sql
SELECT 
  ad_group_criterion.criterion_id,
  ad_group_criterion.keyword.text,
  ad_group_criterion.keyword.match_type,
  ad_group_criterion.status,
  campaign.name,
  ad_group.name
FROM ad_group_criterion
WHERE ad_group.id = 123456789
  AND ad_group_criterion.type = 'KEYWORD'
  AND ad_group_criterion.negative = false
```

#### Keyword-Performance analysieren
```sql
SELECT 
  campaign.name,
  ad_group.name,
  ad_group_criterion.keyword.text,
  ad_group_criterion.keyword.match_type,
  ad_group_criterion.quality_info.quality_score,
  metrics.impressions,
  metrics.clicks,
  metrics.cost_micros / 1000000 as cost_eur,
  metrics.conversions
FROM keyword_view
WHERE segments.date DURING LAST_30_DAYS
  AND ad_group_criterion.status = 'ENABLED'
ORDER BY metrics.cost_micros DESC
```

#### Low Quality Score Keywords finden
```sql
SELECT 
  campaign.name,
  ad_group.name,
  ad_group_criterion.keyword.text,
  ad_group_criterion.quality_info.quality_score,
  metrics.cost_micros / 1000000 as cost_eur,
  metrics.impressions,
  metrics.clicks
FROM keyword_view
WHERE ad_group_criterion.quality_info.quality_score <= 5
  AND metrics.impressions > 100
  AND segments.date DURING LAST_30_DAYS
ORDER BY metrics.cost_micros DESC
```

### Negative Keywords abfragen

#### Account-Level Negatives (Shared Sets)
```sql
-- Alle Negative Keyword Listen (Shared Sets) abfragen
SELECT
  shared_set.id,
  shared_set.name,
  shared_set.status
FROM shared_set
WHERE shared_set.type = 'NEGATIVE_KEYWORDS'
  AND shared_set.status = 'ENABLED'
```

#### Keywords in Shared Sets
```sql
-- Alle Keywords in Shared Sets abfragen
SELECT
  shared_criterion.shared_set,
  shared_criterion.keyword.text,
  shared_criterion.keyword.match_type
FROM shared_criterion
WHERE shared_criterion.type = 'KEYWORD'
```

#### Campaign-Level Negatives
```sql
-- Campaign-Level negative Keywords
SELECT
  campaign.name,
  campaign_criterion.keyword.text,
  campaign_criterion.keyword.match_type
FROM campaign_criterion
WHERE campaign_criterion.type = 'KEYWORD'
  AND campaign_criterion.negative = true
  AND campaign.id IN (123456789, 987654321)  -- Optional: spezifische Kampagnen
```

#### Ad Group-Level Negatives
```sql
-- Ad Group-Level negative Keywords
SELECT
  campaign.name,
  ad_group.name,
  ad_group_criterion.keyword.text,
  ad_group_criterion.keyword.match_type
FROM ad_group_criterion
WHERE ad_group_criterion.type = 'KEYWORD'
  AND ad_group_criterion.negative = true
```

### Search Terms Analyse

#### Non-Converting Search Terms (für negative Keywords)
```sql
-- Teure non-converting Search Terms identifizieren
SELECT   
  search_term_view.search_term,  
  SUM(metrics.cost_micros) / 1000000 as cost_eur,  
  SUM(metrics.clicks) as clicks,
  SUM(metrics.conversions) as conversions,
  campaign.name,
  ad_group.name
FROM search_term_view  
WHERE segments.date DURING LAST_30_DAYS  
  AND metrics.conversions = 0  
  AND metrics.cost_micros > 1000000  -- > 1 EUR
GROUP BY 1, 5, 6
ORDER BY 2 DESC
```

#### Search Terms mit negativen Keywords prüfen
```sql
-- Prüfe ob bestimmte Search Terms blockiert werden sollten
-- Ersetze [NEGATIVE_KEYWORD] mit dem zu prüfenden Begriff
SELECT 
  search_term_view.search_term,
  SUM(metrics.impressions) as impressions,
  SUM(metrics.clicks) as clicks,
  SUM(metrics.cost_micros) / 1000000 as cost_eur,
  SUM(metrics.conversions) as conversions
FROM search_term_view
WHERE search_term_view.search_term LIKE '%laufschuhe%'  -- Beispiel
  AND segments.date DURING LAST_30_DAYS
GROUP BY 1
ORDER BY 3 DESC
```

---

## Häufige Fehler vermeiden

### ❌ Zu viele Exact Match negative Keywords

| Problem | Auswirkung | Lösung |
|---------|------------|--------|
| Exact Match blockiert nur exakte Anfrage | Varianten laufen weiter durch | Phrase Match verwenden für Phrasen |

### ❌ Broad Match zu großzügig bei negativen Keywords

| Problem | Auswirkung | Lösung |
|---------|------------|--------|
| Broad Match blockiert zu viel Traffic | Relevanter Traffic wird blockiert | Im Zweifel Phrase oder Exact Match verwenden |

### ❌ Close Variants bei negativen Keywords vergessen

| Problem | Auswirkung | Lösung |
|---------|------------|--------|
| Nur Singular hinzugefügt | Plural läuft durch | Singular UND Plural separat hinzufügen |

### ❌ Duplikate nicht prüfen

| Problem | Auswirkung | Lösung |
|---------|------------|--------|
| Broad Match macht Phrase überflüssig | Unnötige Keywords verwalten | Vor Hinzufügen auf Redundanzen prüfen |

---

## Display Network Besonderheiten

| Regel | Erklärung |
|-------|-----------|
| **Alle negativen Keywords = Exact Match** | Im Display Network werden negative Keywords immer wie Exact Match behandelt |
| **Blockiert themenverwandte Seiten** | Negative Keywords blockieren auch Seiten, die thematisch verwandt sind |
| **Max. 1.000 negative Keywords auf Account-Level** | Limit für Shared Sets im Display Network |

---

## Integration mit anderen Guides

- **Search Terms Analyse**: `../search/insights_analysis.md`
- **Campaign Optimization**: `../search/campaign_optimization.md`
- **Editor Import Format**: `../utilities/editor_import.md`
- **Account Structure**: `../reference/account_structure.md`
- **GAQL Reference**: `../reference/gaql_reference.md`

---

## Quick Reference: Match Type Entscheidung

### Für positive Keywords

| Match Type | Einsatz | Beispiel | Wann verwenden |
|------------|---------|----------|----------------|
| **Broad Match** | Maximale Reichweite | `laufschuhe` | ✅ Für Reichweite (mit Negatives absichern)<br>✅ Nur mit Smart Bidding + Conversion-Tracking<br>⚠️ Regelmäßig Suchbegriffe prüfen |
| **Phrase Match** | Gezielte Steuerung | `"laufschuhe kaufen"` | ✅ Für relevante Wortgruppen<br>✅ Wenn Wortgruppe wichtig ist<br>✅ Balance zwischen Reichweite und Kontrolle |
| **Exact Match** | Maximale Präzision | `[laufschuhe kaufen]` | ✅ Für maximale Kontrolle<br>✅ Für High-Converting Terms<br>✅ Wenn Budget limitiert |

### Für negative Keywords

| Match Type | Einsatz | Beispiel | Wann verwenden |
|------------|---------|----------|----------------|
| **Broad Match** | Wettbewerber & Marken | `konkurrenz marke` | ⚠️ NUR für Wettbewerber & fremde Marken<br>⚠️ Vorsicht: kann zu viel blockieren |
| **Phrase Match** | Problematische Wortgruppen | `"unter 10 euro"` | ✅ Für problematische Wortkombinationen<br>✅ Empfohlen für die meisten Fälle |
| **Exact Match** | Spezifische Ausschlüsse | `[schwimmunterricht]` | ✅ Für generische Einzelbegriffe<br>✅ Für spezifische Ausschlüsse |
| **Im Zweifel** | - | - | **Lieber Exact/Phrase als Broad** |

### Zusammenfassung & Empfehlungen

**Grundregeln:**
- ✅ Immer Kleinschreibung verwenden
- ✅ Regelmäßig Suchbegriffe auswerten
- ✅ Keyword-Listen kontinuierlich optimieren

**Match Types gezielt einsetzen:**
- **Broad**: Für Reichweite (mit Negatives absichern)
- **Phrase**: Für relevante Wortgruppen
- **Exact**: Für maximale Präzision

**Kritische Unterschiede beachten:**
- ⚠️ Negative Keywords haben **KEINE Close Variants**
- ⚠️ Broad Match verhält sich bei negativen Keywords anders (restriktiver)
- ⚠️ Singular/Plural müssen bei negativen Keywords separat hinzugefügt werden

---

*Zuletzt aktualisiert basierend auf Google Ads Hilfe: https://support.google.com/google-ads/answer/12437241*
