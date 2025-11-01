# Google Ads LLM Reference

Ein umfassendes Referenz-Repository für LLM-gestützte Google Ads Optimierung und Analyse.

## 🎯 Über dieses Projekt

Dieses Repository dient als spezialisiertes Projektwissen für Large Language Models (z.B. Claude) im Kontext von Google Ads Marketing. Es stellt strukturiertes Wissen und Best Practices bereit, um LLMs bei der Analyse, Optimierung und Verwaltung von Google Ads Kampagnen zu unterstützen.

**Hinweis**: Dies ist ein "Quick Start" Auszug und dient als Beispiel-Implementation. Die vollständige produktive Version mit erweiterten Features und umfassenderer Dokumentation kann auf [webmasterei-prange.de](https://webmasterei-prange.de/) erworben werden.

## 📋 Inhaltsverzeichnis

- [Features](#-features)
- [Dokumentationsstruktur](#-dokumentationsstruktur)
- [Verwendung](#-verwendung)
- [Enthaltene Module](#-enthaltene-module)
- [Zielgruppe](#-zielgruppe)
- [Vollversion](#-vollversion)
- [Lizenz](#-lizenz)
- [Autor](#-autor)

## ✨ Features

- **🔍 Strukturiertes Google Ads Wissen**: Aufbereitet für optimale LLM-Verarbeitung
- **📊 GAQL Query Templates**: Vorgefertigte Queries für Search Terms Analyse
- **🎯 Keywords Management**: Vollständiger Guide zu positiven und negativen Keywords
- **💡 Best Practices**: Bewährte Workflows und Optimierungsstrategien
- **🤖 LLM-optimiert**: Speziell formatiert für maximale Verständlichkeit durch KI-Assistenten

## 📁 Dokumentationsstruktur

```
google_ads_llm_reference/
├── google_ads/
│   ├── reference/
│   │   └── keywords.md          # Vollständiger Guide zu Keywords & Match Types
│   └── search/
│       └── terms_analysis.md    # Search Terms Analyse & Optimierung
├── LICENSE                       # MIT License
└── README.md                     # Diese Datei
```

## 🚀 Verwendung

### Für LLM-Integration

1. **Repository als Kontext laden**: Fügen Sie die relevanten Markdown-Dateien als Projektwissen zu Ihrem LLM hinzu
2. **Spezifische Analysen anfordern**: Nutzen Sie die GAQL Queries aus `terms_analysis.md` für datengetriebene Optimierungen
3. **Keyword-Strategien entwickeln**: Verwenden Sie die Match Type Regeln aus `keywords.md` als Grundlage

### Beispiel-Prompts

```
"Analysiere die Search Terms basierend auf dem Drei-Kategorien-Ansatz 
(Performer, Under Target, Non Performer) und erstelle Handlungsempfehlungen."
```

```
"Erstelle eine negative Keyword-Liste unter Beachtung der 
unterschiedlichen Match Type Regeln für negative Keywords."
```

```
"Generiere eine GAQL Query zur Identifikation von High-Performing Keywords 
mit einem Mindestumsatz von 1000€."
```

## 📚 Enthaltene Module

### 1. Keywords Reference (`google_ads/reference/keywords.md`)

Umfassender Guide zu Google Ads Keywords mit:

- **Match Types**: Broad, Phrase, Exact Match für positive Keywords
- **Negative Keywords**: Spezielle Match Type Regeln und Unterschiede
- **Close Variants**: Verständnis von Synonymen, Rechtschreibfehlern, Varianten
- **Normalisierung**: Kleinschreibung, Sonderzeichen, Leerzeichen
- **Best Practices**: Workflows für Keyword-Management
- **GAQL Queries**: Fertige Queries für Keyword-Analyse

**Highlights**:
- ✅ 40+ praktische Beispiele
- ✅ Detaillierte Vergleichstabellen
- ✅ Kritische Unterschiede zwischen positiven und negativen Keywords
- ✅ Query-Templates für API-Integration

### 2. Search Terms Analysis (`google_ads/search/terms_analysis.md`)

Strategischer Guide zur Optimierung durch Search Terms Analyse:

- **Drei-Kategorien-Ansatz**: Performer, Under Target, Non Performer
- **GAQL Query Templates**: Top 100 Performer, Under Target Analysis, Non Performer Identification
- **Datenvisualisierung**: Python-Code für Pandas/Excel-Export
- **Aktionsstrategien**: Wann Keywords hinzufügen, wann ausschließen
- **ROI-Optimierung**: ROAS-basierte Entscheidungskriterien

**Highlights**:
- ✅ Fertige SQL-Queries für Google Ads API
- ✅ Python-Code für Datenverarbeitung
- ✅ Decision Trees für Keyword-Entscheidungen
- ✅ Praktische Schwellenwerte und Metriken

## 👥 Zielgruppe

Dieses Repository richtet sich an:

- **🤖 LLM-Entwickler**: Integration von Google Ads Expertise in KI-Assistenten
- **📊 PPC Manager**: Strukturiertes Wissen für datengetriebene Optimierungen
- **💻 Marketing Automation Engineers**: API-Queries und Automatisierungs-Workflows
- **🎓 Google Ads Lernende**: Verständliche Erklärungen mit praktischen Beispielen

## 🔗 Vollversion

Diese Open-Source Version enthält die Kernkonzepte und grundlegenden Guides. Die **vollständige produktive Version** beinhaltet zusätzlich:

- 🎯 Erweiterte Kampagnenstruktur-Strategien
- 📈 Bid Management Algorithmen
- 🔄 Automatisierte Optimierungs-Workflows
- 📊 Advanced GAQL Query Library
- 🛠️ Python/API Integration Templates
- 📱 Responsive Search Ads Optimierung
- 💰 Budget Allocation Strategien
- 🎨 Ad Copy Best Practices

**Mehr Informationen**: [webmasterei-prange.de](https://webmasterei-prange.de/)

## 📜 Lizenz

Dieses Projekt ist unter der [MIT License](LICENSE) lizenziert.

```
MIT License - Copyright (c) 2025 Bernhard Prange
```

Sie dürfen:
- ✅ Kommerzielle Nutzung
- ✅ Modifikation
- ✅ Verteilung
- ✅ Private Nutzung

Bedingung: Nennung des ursprünglichen Autors

## 👨‍💻 Autor

**Bernhard Prange**
- 🌐 Website: [webmasterei-prange.de](https://webmasterei-prange.de/)
- 📧 Für Anfragen zur Vollversion oder Support

---

## 🤝 Beitragen

Da dies eine Beispiel-Version ist, werden Pull Requests für diese Repository-Version nicht angenommen. Für Feature-Requests oder Bug-Reports zur Vollversion kontaktieren Sie bitte direkt über die Website.

## ⚡ Quick Start

1. **Repository klonen**:
```bash
git clone https://github.com/[your-username]/google_ads_llm_reference.git
```

2. **Dokumentation durchsuchen**:
```bash
cd google_ads_llm_reference
ls -R google_ads/
```

3. **In LLM integrieren**: Fügen Sie die `.md` Dateien als Kontext zu Ihrem bevorzugten LLM hinzu

4. **Erste Analyse starten**: Nutzen Sie die GAQL Queries aus `terms_analysis.md`

---

**Status**: 📝 Quick Start Version  
**Letzte Aktualisierung**: November 2025  
**Version**: 1.0.0 (Beispiel-Implementation)