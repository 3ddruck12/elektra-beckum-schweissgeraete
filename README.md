# Elektra Beckum – Schweißgeräte-Dokumentation

Sammlung technischer Unterlagen für ältere **Elektra Beckum** Schutzgas-Schweißgeräte (MIG/MAG).  
Ziel ist es, Schaltpläne, Explosionszeichnungen, Handbücher und Teilelisten **je Modell** an einem Ort zu finden.

> Elektra Beckum wurde 2006 von Metabo übernommen. Viele Originalunterlagen sind nur noch schwer auffindbar – dieses Repository soll das ändern.

## Modellkatalog

Vollständige Übersicht nach Bauzeit und Serie: **[docs/MODELKATALOG.md](docs/MODELKATALOG.md)**

| Epoche | Serie | Zeitraum | Modelle |
|--------|-------|----------|---------|
| 🏭 Frühphase | [Industrie / Trafo](models/industrie/trafo/) | ca. 1980–1990 | 230/300/350 EC & SEC |
| 🏭 Ausbau | [Industrie / E-Serie](models/industrie/e-serie/) | ca. 1990–2000 | 301 E, 351 E |
| ⚙️ Modular | [Industrie / EP-Serie](models/industrie/ep-serie/) | ca. 1995–2005 | 232–502 EP |
| 🔧 Werkstatt | [Profiline / TopLine](models/profiline/) | ca. 1995–2005 | 130 TopLine – 230 ET |

→ Alle Modelle mit Links: [models/README.md](models/README.md)

## Dokumente vorhanden

| Modell | Serie | Inhalt |
|--------|-------|--------|
| [160/35 ET COMBI](models/profiline/160-35-ET-COMBI/) | Profiline | Explosionszeichnungen |
| [160/60 ET COMBI](models/profiline/160-60-ET-COMBI/) | Profiline | Schaltplan |
| [180/40 ET COMBI](models/profiline/180-40-ET-COMBI/) | Profiline | Schaltplan |
| [210/40 ET](models/profiline/210-40-ET/) | Profiline | Schaltplan |
| [230–260/60 ET](models/profiline/230-260-60-ET/) | Profiline | Schaltplan |

### Gemeinsame Dokumente

Unter [`docs/gemeinsam/`](docs/gemeinsam/) liegen Unterlagen, die für mehrere Modelle gelten (z. B. Bedienfeld-Übersichten).

## Ordnerstruktur

```
models/
├── industrie/
│   ├── trafo/          # 230/300/350 EC & SEC
│   ├── e-serie/        # 301 E, 351 E
│   └── ep-serie/       # 232–502 EP
└── profiline/          # TopLine, TL, ET Combi
    └── <Modell>/
        ├── README.md
        ├── schaltplaene/
        ├── exploded-views/
        ├── manuals/
        └── teilelisten/
```

## Mitmachen

Fehlt ein Modell oder ein Dokument? Siehe [CONTRIBUTING.md](CONTRIBUTING.md).

## Rechtliches

Die hochgeladenen Unterlagen stammen aus öffentlich zugänglichen oder privaten Archiven und dienen ausschließlich der **Reparatur und Wartung** alter Geräte.  
Markenrechte an „Elektra Beckum“ und „Metabo“ liegen bei den jeweiligen Rechteinhabern.

Lizenz: [Creative Commons BY-SA 4.0](LICENSE) – Beiträge bitte unter derselben Lizenz einreichen.
