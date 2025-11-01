# Search Terms Analysis Guide – Keyword-Optimierung

## Übersicht

### Was sind Search Terms?

**Search Terms** sind die tatsächlichen Suchanfragen, die Nutzer bei Google eingeben und die Ihre Anzeigen auslösen. Sie unterscheiden sich von **Keywords**, die Sie in Ihren Kampagnen buchen.

**Beispiel:**
- **Gebuchtes Keyword**: `werkzeug kaufen` (Broad Match)
- **Ausgelöste Search Terms**: 
  - "werkzeug online kaufen" ✅ (als Keyword hinzufügen)
  - "professionelles werkzeug bestellen" ✅ (als Keyword hinzufügen)
  - "werkzeug mieten" ❌ (als Negative ausschließen)
  - "werkzeug anleitung" ❌ (als Negative ausschließen)

### Zweck der Analyse

Die Search Terms Analyse dient zwei Hauptzielen:

1. **Keywords hinzufügen**: High-performing Terms als Exact/Phrase Match Keywords buchen
2. **Keywords ausschließen**: Irrelevante/ineffiziente Terms als Negative Keywords blockieren

### Drei-Kategorien-Ansatz

Diese Analyse basiert auf drei Datenquellen:

| Kategorie | Zweck | Hauptkriterium | Aktion |
|-----------|-------|----------------|--------|
| **🟢 Performer** | Best-Practice Keywords identifizieren | Conv Value > 0 & Convs > 0 | Als Exact/Phrase hinzufügen |
| **🟡 Under Target** | Ineffiziente Terms evaluieren | ROAS < Ziel-ROAS | Beobachten (≥50%) oder Negieren (<50%) |
| **🔴 Non Performer** | Budget-Verschwendung stoppen | Convs ≈ 0 & Cost hoch | Als Negative ausschließen |

---

## 1. Daten extrahieren

### Query 1: Performer (Top 100)

**Ziel**: Die besten Search Terms identifizieren, die bereits konvertieren

```sql
SELECT 
  search_term_view.search_term,
  campaign.name,
  ad_group.name,
  ad_group_criterion.keyword.text as matched_keyword,
  search_term_view.search_term_match_type,
  metrics.clicks,
  metrics.impressions,
  metrics.cost_micros / 1000000 as cost_eur,
  metrics.ctr,
  metrics.conversions,
  metrics.conversions_value as conversion_value,
  (metrics.conversions_value / (metrics.cost_micros / 1000000)) as roas
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
  AND metrics.conversions_value > 0
  AND metrics.conversions > 0
ORDER BY 
  metrics.cost_micros DESC, 
  metrics.conversions_value DESC, 
  metrics.conversions DESC
LIMIT 100
```

**Output-Beispiel:**

| Search Term | Cost € | Convs | Conv Value € | ROAS | CTR |
|-------------|--------|-------|--------------|------|-----|
| professionelles werkzeug set | 245.50 | 12 | 1.890 | 7.70 | 4.2% |
| werkzeug online bestellen | 189.30 | 8 | 1.234 | 6.52 | 3.8% |

### Query 2: Under Target (Top 100)

**Ziel**: Terms mit Conversions, aber unter Ziel-ROAS

**⚠️ Voraussetzung**: ROAS-Ziel abrufen
- **Direkt aus Kampagne**: Siehe `gaql_reference.md` → "Bidding Strategies & Goals" für Query zum Abruf von `target_roas` / `target_cpa`
- **Alternative**: Aus Notion laden (z.B. via API oder manuell einfügen)

```sql
SELECT 
  search_term_view.search_term,
  campaign.name,
  ad_group.name,
  ad_group_criterion.keyword.text as matched_keyword,
  search_term_view.search_term_match_type,
  metrics.clicks,
  metrics.impressions,
  metrics.cost_micros / 1000000 as cost_eur,
  metrics.ctr,
  metrics.conversions,
  metrics.conversions_value as conversion_value,
  (metrics.conversions_value / (metrics.cost_micros / 1000000)) as roas
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
  AND (metrics.conversions_value / (metrics.cost_micros / 1000000)) < [ROAS_TARGET]
  -- Beispiel: [ROAS_TARGET] = 3.0 für Ziel-ROAS von 3:1
ORDER BY 
  metrics.cost_micros DESC, 
  metrics.conversions_value DESC, 
  metrics.conversions DESC
LIMIT 100
```

**Anpassung**: Ersetze `[ROAS_TARGET]` mit dem tatsächlichen Zielwert:
- Abruf per GAQL: Siehe `gaql_reference.md` → "Bidding Strategies & Goals" (Campaign-Level oder Portfolio)
- Beispielwerte: `3.0` (300% ROAS), `5.0` (500% ROAS), `8.0` (800% ROAS)

| Search Term | Cost € | Convs | ROAS | Ziel |
|-------------|--------|-------|------|------|
| werkzeug günstig | 234.50 | 15 | 1.92 | 3.0 |
| werkzeug sale | 178.20 | 8 | 1.80 | 3.0 |

### Query 3: Non Performer (Top 100)

**Ziel**: Kostspielige Terms ohne nennenswerte Conversions

```sql
SELECT 
  search_term_view.search_term,
  campaign.name,
  ad_group.name,
  ad_group_criterion.keyword.text as matched_keyword,
  search_term_view.search_term_match_type,
  metrics.clicks,
  metrics.impressions,
  metrics.cost_micros / 1000000 as cost_eur,
  metrics.ctr,
  metrics.conversions,
  metrics.conversions_value as conversion_value
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
  AND metrics.conversions < 0.1
  AND metrics.conversions_value < 0.1
ORDER BY 
  metrics.cost_micros DESC,
  metrics.clicks DESC
LIMIT 100
```

| Search Term | Cost € | Clicks | CTR | Convs |
|-------------|--------|--------|-----|-------|
| werkzeug anleitung pdf | 145.20 | 78 | 0.8% | 0 |
| kostenlose werkzeuge | 98.50 | 124 | 1.2% | 0 |

---

## 2. Analyse & Keyword-Vorschläge generieren

### Workflow: Extract → Analyze → Recommend

| Phase | Aktivität |
|-------|-----------|
| **1. Extract** | Alle 3 Queries ausführen |
| **2. Analyze** | Kategorien durchgehen, Kampagnenziel laden (siehe `gaql_reference.md` → "Bidding Strategies & Goals"). Bei automatisierten Strategien (`TARGET_ROAS`, `TARGET_CPA`, `MAXIMIZE_CONVERSIONS`, `MAXIMIZE_CONVERSION_VALUE`): Terms ≥50% vom Ziel beobachten, <50% negieren. |
| **3. Recommend** | Keyword-Vorschläge nach Matrix generieren |

---

## 3. Kategorie-spezifische Analyse

### 🟢 Kategorie 1: Performer

**Ziel**: Die besten Search Terms als Keywords hinzufügen

#### Analysekriterien

| Metrik | Schwellenwert | Bedeutung |
|--------|---------------|-----------|
| **ROAS** | >5.0 | Exzellente Rentabilität |
| **Conv Rate** | >5% | Sehr hohe Conversion-Wahrscheinlichkeit |
| **CTR** | >3% | Hohe Relevanz |
| **Conversions** | >3 | Statistisch signifikant |

#### Keyword-Vorschläge erstellen

**Entscheidungsmatrix:**

| ROAS | Conv Rate | Conversions | CTR | Aktion | Match Type |
|------|-----------|-------------|-----|--------|------------|
| >8.0 | >10% | >10 | >5% | **Sofort hinzufügen** | Exact |
| 5.0-8.0 | >7% | >5 | >4% | **Hinzufügen** | Exact |
| 4.0-5.0 | >5% | >3 | >3% | **Hinzufügen** | Phrase |
| 3.0-4.0 | >3% | >2 | >2% | **Test in neuer Ad Group** | Phrase |

**Beispiel-Output:**
```
[professionelles werkzeug set]      # ROAS 7.70, 12 Convs (Exact P1)
[werkzeug online bestellen]         # ROAS 6.52, 8 Convs (Exact P2)
"industrie werkzeug kaufen"         # ROAS 4.23, 4 Convs (Phrase Test)
```

**Match Type Regel:** Broad/Phrase Terms → Als Exact hinzufügen | Exact Terms → Prüfen ob bereits als Keyword vorhanden

---

### 🟡 Kategorie 2: Under Target

**Ziel**: Entscheiden ob beobachten oder ausschließen

#### Analysekriterien

**ROAS unter Ziel** (Abruf siehe `gaql_reference.md` → "Bidding Strategies & Goals")

**Hinweis:** Bei automatisierten Gebotsstrategien (Target ROAS, Target CPA, Maximize Conversions) sind manuelle Bid-Anpassungen nicht möglich.

| ROAS vs. Ziel | Conv Value | Conversions | Empfehlung |
|---------------|------------|-------------|------------|
| 70-95% von Ziel | >100€ | >5 | **Beobachten** (Smart Bidding lernt noch) |
| 50-70% von Ziel | >50€ | >3 | **Beobachten** (Grenzbereich) |
| <50% von Ziel | Any | Any | **Als Negative ausschließen** |

#### Entscheidungslogik (Beispiel: Ziel-ROAS = 3.0)

| Search Term | ROAS | % vom Ziel | Empfehlung |
|-------------|------|-----------|------------|
| werkzeug angebot | 2.61 | 87% | ✅ Beobachten (nah am Ziel) |
| werkzeug günstig | 1.92 | 64% | ⚠️ Beobachten (Grenzbereich) |
| werkzeug reduziert | 0.85 | 28% | ❌ Negieren (weit unter Ziel) |

**Entscheidungsregel:**
- **≥50% vom Ziel**: Beobachten (Smart Bidding optimiert automatisch)
- **<50% vom Ziel**: Als Negative ausschließen (Exact/Phrase Match)

---

### 🔴 Kategorie 3: Non Performer

**Ziel**: Budget-Verschwendung durch Negative Keywords stoppen

#### Analysekriterien

| Cost (30d) | Clicks | CTR | Intent-Typ | Negative Match Type |
|------------|--------|-----|------------|---------------------|
| >100€ | >50 | <0.5% | Informational | **Broad** |
| >50€ | >30 | <1% | Low Intent | **Broad** |
| >20€ | >15 | <1.5% | Specific Phrase | **Phrase** |
| >10€ | >10 | <2% | Exact Term | **Exact** |

#### Intent-basierte Kategorisierung

| Intent | Beispiele | Match Type | Confidence |
|--------|-----------|------------|------------|
| **Informational** | "anleitung", "wie", "warum", "tutorial" | Broad | 🟢 98% |
| **Low Commercial** | "kostenlos", "gratis", "umsonst" | Broad | 🟢 99% |
| **Wrong Service** | "mieten", "leihen", "verleih" | Broad | 🟢 95% |
| **Job/Career** | "job", "karriere", "ausbildung" | Broad | 🟢 100% |
| **Competitor** | Wettbewerber-Namen | Broad | 🟢 99% |
| **Price Hunter** | "unter X euro", "billigste" | Phrase | 🟡 85% |
| **Specific Bad** | Exakte unperformende Terms | Exact | 🟡 75% |

#### Negative Keywords generieren

**Broad Match** (Account/Campaign Level):
```
anleitung, kostenlos, mieten, verleih, job, tutorial
```

**Phrase Match** (Campaign Level):
```
"unter 20 euro", "billig kaufen", "selber bauen"
```

**Exact Match** (Ad Group Level):
```
[werkzeug gebraucht], [kostenlose beratung]
```

#### False Positive Check

**⚠️ Wichtig**: Vor dem Hinzufügen prüfen!

```sql
-- Impact Check: Wie viele Impressions würden blockiert?
SELECT 
  search_term_view.search_term,
  SUM(metrics.impressions) as total_impressions,
  SUM(metrics.conversions) as total_conversions
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
  AND search_term_view.search_term LIKE '%anleitung%'
GROUP BY 1
ORDER BY 2 DESC
```

**Warnschwellen:**
- Conversions >0 → Manuell reviewen
- Impressions >10% der Campaign → Phrase/Exact statt Broad
- CTR >2% → Möglicherweise falsche Kategorisierung

## 4. Konsolidierte Entscheidungsmatrix

### Matrix 1: Keywords hinzufügen (aus Performer + Under Target)

| ROAS | Conv Value (30d) | Conversions | CTR | Aktion | Match Type | Priorität |
|------|------------------|-------------|-----|--------|------------|-----------|
| >8.0 | >500€ | >10 | >5% | Sofort hinzufügen | **Exact** | 🔴 Kritisch |
| 5.0-8.0 | >200€ | >5 | >4% | Hinzufügen | **Exact** | 🟠 Hoch |
| 4.0-5.0 | >100€ | >3 | >3% | Hinzufügen | **Phrase** | 🟡 Mittel |
| 3.0-4.0 | >50€ | >2 | >2% | Test Ad Group | **Phrase** | 🟢 Niedrig |
| <3.0 | <50€ | <2 | <2% | Beobachten | - | ⚪ Keine Aktion |

### Matrix 2: Negative Keywords (aus Non Performer + Under Target)

| Cost (30d) | CTR | Conversions | ROAS vs. Ziel | Match Type | Level | Confidence |
|------------|-----|-------------|---------------|------------|-------|------------|
| >100€ | <0.5% | 0 | - | **Broad** | Account | 🟢 98% |
| >50€ | <1.0% | 0 | - | **Broad** | Campaign | 🟢 95% |
| >20€ | <1.5% | 0 | - | **Phrase** | Campaign | 🟡 85% |
| >10€ | <2.0% | 0 | - | **Exact** | Ad Group | 🟡 75% |
| Any | Any | >0 | <50% von Ziel | **Exact/Phrase** | Ad Group | 🟠 60% |

### Matrix 3: Ad Group Erstellung

| Kriterium | Schwellenwert | Aktion |
|-----------|---------------|--------|
| **Thematischer Cluster** | >10 verwandte Performer | Neue Ad Group mit dediziertem Theme |
| **Landing Page Mismatch** | Clicks >100, aber andere URL besser | Neue Ad Group mit optimierter Landing Page |
| **Geografie-Spezifisch** | >50% Clicks aus einer Region | Geo-targeted Ad Group |
| **Produkt-Spezifisch** | Search Terms nennen Produkt | Produkt-spezifische Ad Group |
| **ROAS-Cluster** | >5 Terms mit ROAS >8.0 | Premium Ad Group (Smart Bidding priorisiert automatisch) |

---

## Spezialfälle & Best Practices

### 1. Cross-Campaign Kannibalisierung

**Query:**
```sql
-- Rohdaten für Search Terms abrufen
SELECT 
  search_term_view.search_term, 
  campaign.name, 
  campaign.id,
  metrics.cost_micros
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
ORDER BY search_term_view.search_term
```

**Python-Aggregation für Kampagnen-Konflikte:**
```python
from collections import defaultdict
term_campaigns = defaultdict(lambda: {'campaigns': set(), 'cost': 0})
for row in results:
    term = row.search_term_view.search_term
    term_campaigns[term]['campaigns'].add(row.campaign.id)
    term_campaigns[term]['cost'] += row.metrics.cost_micros

# Nur Terms mit >1 Kampagne
conflicts = {
    term: {'campaign_count': len(data['campaigns']), 'cost_eur': data['cost'] / 1_000_000}
    for term, data in term_campaigns.items()
    if len(data['campaigns']) > 1
}
```

**Prioritäts-Hierarchie:**
1. Exact > Phrase > Broad
2. Brand > Non-Brand
3. High-Converting > Generic

**Lösung**: Negative in niedrig-priorisierter Kampagne hinzufügen

### 2. Brand Protection

**Standard Negatives:**
```
konkurrent_marke_1, konkurrent_marke_2  # Broad Match
"vs [ihre_marke]", "alternative zu"     # Phrase Match
```

### 3. Singular/Plural Varianten

**Problem**: `schuh` blockiert NICHT `schuhe`  
**Lösung**: Broad Match Negatives blockieren meist beide Varianten automatisch

### 4. Trend-Begriffe identifizieren

**Query**: Terms mit >2× Clicks in letzten 7d vs. vorherige 23d  
**Aktion**: High CTR + Trend → Sofort als Keyword hinzufügen

---

## 5. Report-Output & Implementierung

## Report-Template (kompakt)

```markdown
# Search Terms Report – [Campaign] – KW [XX]
**ROAS-Ziel**: [X.X] (aus Kampagne via GAQL) | **Zeitraum**: 30d | **Datum**: [TT.MM.YYYY]

## 📊 Zusammenfassung
| Kategorie | Terms | Aktion |
|-----------|-------|--------|
| 🟢 Performer | 42 | 18 hinzufügen |
| 🟡 Under Target | 28 | 15 beobachten, 13 negieren |
| 🔴 Non Performer | 73 | 45 negieren |

**Einsparung**: €890/Monat | **ROAS**: +12% | **CTR**: +0.9%

---

## ✅ Keywords hinzufügen (18)

**Exact Match – Priorität 1 (ROAS >8.0)**
```
[professionelles werkzeug set]      # ROAS 9.2, €245, 12 Convs
[qualitätswerkzeug deutschland]     # ROAS 8.5, €189, 10 Convs
[werkzeug set online bestellen]     # ROAS 8.1, €156, 8 Convs
```

**Exact Match – Priorität 2 (ROAS 5.0-8.0)**
```
[werkzeug für profis]               # ROAS 6.8, €98, 5 Convs
# ... weitere Keywords
```

**Phrase Match – Test**
```
"werkzeug deutschland kaufen"       # ROAS 4.5, €56, 3 Convs
```

---

## ⚠️ Under Target – Entscheidungen

**Beobachten (≥50% vom Ziel)**
```
werkzeug günstig                    # ROAS 1.9 (64% vom Ziel 3.0)
werkzeug sale                       # ROAS 1.8 (60% vom Ziel 3.0)
werkzeug angebot                    # ROAS 2.6 (87% vom Ziel 3.0)
```

**Als Negative ausschließen (<50% vom Ziel)**
```
[werkzeug reduziert]                # ROAS 0.85 (28% vom Ziel)
[werkzeug testversion]              # ROAS 1.2 (40% vom Ziel)
```

---

## ❌ Negative Keywords (45)

**Broad Match** (Account Level):
```
anleitung, kostenlos, mieten, verleih, leasing, job, tutorial, pdf
```

**Phrase Match** (Campaign Level):
```
"unter 20 euro", "billig kaufen", "selber bauen", "gebraucht kaufen"
```

**Exact Match** (Ad Group Level):
```
[werkzeug gebraucht], [kostenlose beratung], [werkzeug testversion]
```

---

## 💰 Impact

| Kategorie | Cost (30d) | Einsparung |
|-----------|------------|------------|
| Informational | €247 | €247/M |
| Low Commercial | €198 | €198/M |
| Wrong Service | €167 | €167/M |
| Price Hunters | €156 | €156/M |
| Under Target | €122 | €122/M |
| **GESAMT** | **€890** | **€890/M** |

**Performance**: ROAS +12% | CTR +0.9% | Quality Score +1.2

---

```

### Automatisierungs-Skript (Konzept)

```python
def analyze_search_terms(customer_id, campaign_ids):
    # 0. Kampagnenziel abrufen (siehe gaql_reference.md → "Bidding Strategies & Goals")
    roas_target = get_campaign_target_roas(customer_id, campaign_ids[0])
    # Oder bei Portfolio: get_portfolio_target_roas(customer_id, bidding_strategy_id)
    
    # 1. Daten laden (3 Queries)
    performers = load_query_1(customer_id, campaign_ids)
    under_target = load_query_2(customer_id, campaign_ids, roas_target)
    non_performers = load_query_3(customer_id, campaign_ids)
    
    # 2. Matrizen anwenden
    keywords = apply_matrix_1(performers)
    negatives = apply_matrix_2(non_performers, under_target)
    
    # 3. Report & CSVs generieren
    return {
        'report_md': generate_report(keywords, negatives),
        'keywords_csv': format_for_editor(keywords),
        'negatives_csv': format_for_editor(negatives)
    }
```

---

## Verweise & Weiterführende Guides

| Thema | Dokument | Inhalt |
|-------|----------|--------|
| **Queries** | `gaql_reference.md` | Non-Converting Terms, Keyword Conflicts, Impact Check |
| **Kampagnenziele** | `gaql_reference.md` → "Bidding Strategies & Goals" | target_roas, target_cpa, Strategietypen (Campaign-Level & Portfolio) |
| **Negatives** | `../reference/keywords.md` | Match Type Matrix, Workflow, Duplikat-Check |
| **Optimierung** | `campaign_optimization.md` | 6-Schritte-Prozess, Standard Listen, DataForSEO |
| **APIs** | `data_for_seo/api_guide.md` | Search Intent, Keyword Ideas, Related Keywords |
| **Import** | `../utilities/editor_import.md` | CSV-Format, Bulk-Upload Best Practices |