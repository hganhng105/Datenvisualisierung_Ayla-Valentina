# Nehmen Ausländer den Deutschen die Jobs weg? – Ein Faktencheck für Bayern

Projekt im Kurs **Simulation und Visualisierung: Datenvisualisierung und Data Story Telling**
Technische Hochschule Nürnberg Georg Simon Ohm · Wintersemester 2026/27

**Team:** Ayla · Valentina
**Abschlusspräsentation:** 26.01.2027

---

## 1. Fragestellung

Ein verbreitetes Vorurteil lautet: *„Je mehr Ausländer in einer Region leben, desto schlechter sind die Jobchancen für Deutsche.“*

Wir prüfen diese Behauptung mit offiziellen Regionaldaten für die **96 Kreise Bayerns** im Zeitraum **2011–2023**:

> Haben Deutsche in Kreisen, in denen der Ausländeranteil stärker gestiegen ist, seltener einen Job?

Das Ergebnis legen wir nicht vorher fest – die Daten sollen antworten.

**Bezug zur Aufgabenstellung:** Das Thema verbindet zwei der genannten Herausforderungen – *Arbeitsmarkt* und *demografischer Wandel* – und betrachtet sie auf Kreisebene, so wie es Lokalmedien tun würden. Wir analysieren bewusst **ein Thema in der Tiefe**.

---

## 2. Daten

| | |
|---|---|
| **Quelle** | INKAR 2025 – Indikatoren und Karten zur Raum- und Stadtentwicklung, Bundesinstitut für Bau-, Stadt- und Raumforschung (BBSR), [www.inkar.de](https://www.inkar.de) |
| **Datei** | `inkar_bayern.parquet` (aus dem Kurs-Repository, Ausschnitt Bayern) |
| **Raumebene** | Kreise: 96 Einheiten (71 Landkreise + 25 kreisfreie Städte) |
| **Zeitraum** | 2011–2023 (Zeitraum, in dem alle Kernindikatoren vorliegen) |

### Verwendete Indikatoren

| INKAR-Kürzel | Indikator | Spalte in `daten_bereinigt.csv` |
|---|---|---|
| `a_ausl_bev` | Ausländeranteil an den Einwohnern (%) | `auslaenderanteil` |
| `q_svw` | Beschäftigtenquote insgesamt (%) | `beschquote_gesamt` |
| `q_svw_ausl` | Beschäftigtenquote Ausländer (%) | `beschquote_ausl` |
| `q_alo` | Arbeitslosenquote insgesamt (%) | `alq_gesamt` |
| `a_alo_ausländer` | Anteil Ausländer an den Arbeitslosen (%) | `anteil_ausl_an_alo` |
| `a_alo_helfer` | Anteil Arbeitsloser mit Anforderungsniveau Helfer (%) | `anteil_helfer_an_alo` |
| `q_svw_ü55` | Quote ältere Beschäftigte, 55+ (%) | `quote_aeltere_besch` |

Zusätzlich abgeleitete Spalten: `Bezirk` (Regierungsbezirk), `Typ` (Landkreis / kreisfreie Stadt), `beschquote_de` (siehe Methodik).

**Bekannte Datenlücken:** `quote_aeltere_besch` fehlt für das Jahr 2012 (alle Kreise), `anteil_helfer_an_alo` hat 3 fehlende Werte.

---

## 3. Methodik

### Beschäftigtenquote der Deutschen (Schätzung)

INKAR enthält keine Beschäftigtenquote ausschließlich für Deutsche. Wir schätzen sie aus den vorhandenen Werten. Die Gesamtquote ist ein gewichteter Mittelwert aus Deutschen und Ausländern:

```
Quote_gesamt   = a · Quote_Ausländer + (1 − a) · Quote_Deutsche

Quote_Deutsche ≈ (Quote_gesamt − a · Quote_Ausländer) / (1 − a)

mit a = Ausländeranteil / 100
```

**Einschränkung:** `a` ist der Ausländeranteil an *allen* Einwohnern, nicht nur an der Bevölkerung im erwerbsfähigen Alter. Der berechnete Wert ist daher eine **Näherung**.

### Vorgehen

1. **Zeitverlauf Bayern 2011–2023:** Entwicklung von Ausländeranteil und Beschäftigtenquote der Deutschen.
2. **Querschnitt 2023:** Streudiagramm der 96 Kreise (Ausländeranteil vs. Beschäftigtenquote der Deutschen).
3. **Veränderungsanalyse (Kernanalyse):** Zuwachs des Ausländeranteils vs. Veränderung der Beschäftigtenquote der Deutschen je Kreis. Durch den Vergleich von *Veränderungen* werden feste Unterschiede zwischen wirtschaftlich starken und schwächeren Kreisen ausgeblendet.
4. **Karte / Top-Flop-Kreise** und Fazit.

---

## 4. Repository-Struktur

```
├── inkar_bayern.parquet          # Rohdaten (INKAR, Bayern)
├── 01_datenaufbereitung.py       # Datenaufbereitung -> daten_bereinigt.csv
├── daten_bereinigt.csv           # bereinigte Daten, Grundlage aller Grafiken
├── 02_grafiken_...ipynb          # Visualisierungen (in Arbeit)
├── requirements.txt              # benötigte Python-Pakete
└── README.md
```

## 5. Ausführen

```bash
pip install -r requirements.txt
python 01_datenaufbereitung.py      # erzeugt daten_bereinigt.csv
```

Anschließend die Notebooks `02_...` in Jupyter bzw. VS Code öffnen und ausführen.

Verwendete Pakete: `pandas`, `pyarrow`, `plotly` (ggf. `geopandas` für Karten).

---

## 6. Einschränkungen

- **Korrelation ist keine Kausalität.** Zuwanderer ziehen häufig dorthin, wo es Arbeit gibt (z. B. München). Ein statistischer Zusammenhang beweist keine Ursache.
- Die Beschäftigtenquote der Deutschen ist **geschätzt** (siehe Methodik).
- Die **Corona-Pandemie (2020)** beeinflusst alle Kreise und wird in den Grafiken markiert.
- Unsere Aussagen gelten auf **Kreisebene**, nicht für einzelne Personen oder Berufe.

---

## 7. Literatur zur Einordnung

- Brücker, H. & Jahn, E. (2010): *Arbeitsmarktwirkungen der Migration: Einheimische Arbeitskräfte gewinnen durch Zuwanderung.* IAB-Kurzbericht 26/2010, Nürnberg.
- Hauptmann, A. & Stips, F. (2025): *Auswirkungen der Zuwanderung aus den neuen EU-Mitgliedsstaaten auf den SGB-II-Leistungsbezug von Einheimischen.* IAB-Forschungsbericht 18/2025, Nürnberg. DOI: [10.48720/IAB.FB.2518](https://doi.org/10.48720/IAB.FB.2518)

---

## 8. Hinweis zur Nutzung generativer KI

Gemäß den Vorgaben des Kurses kennzeichnen wir die Nutzung generativer KI:
Claude (Anthropic) wurde zur **Themenfindung, Datenrecherche und Code-Erstellung** eingesetzt. Alle Ergebnisse wurden von uns geprüft und angepasst. KI-Ausgaben wurden nicht als wissenschaftliche Quelle verwendet; zitierte Literatur wurde in den Originalquellen nachgeprüft.
