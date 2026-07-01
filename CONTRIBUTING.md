# Beitragen

Danke, dass du dieses Archiv mitpflegst! So hilfst du anderen Besitzern alter Elektra-Beckum-Schweißgeräte bei Reparatur und Wartung.

## Was fehlt?

Typische Beiträge:

- Schaltpläne (Scan oder Foto, möglichst scharf und gerade)
- Explosionszeichnungen und Teilelisten
- Bedienungs- und Wartungshandbücher (PDF oder Scan)
- Fotos von Typenschildern (Modell, Seriennummer, Baujahr)
- Hinweise zu typischen Fehlern und Reparaturen

Besonders gesucht: Unterlagen für die **Industrie-Trafo-Serie** (230/300/350 EC & SEC) und die **EP-Serie** – sie sind gut dokumentiert, fehlen aber noch im Repository.

## Neues Modell anlegen

1. Prüfen, ob das Modell bereits im [Modellkatalog](docs/MODELKATALOG.md) existiert
2. Falls nicht: Issue eröffnen oder Ordner in der passenden Serie anlegen:
   - `models/industrie/trafo/` · `e-serie/` · `ep-serie/`
   - `models/profiline/`
3. Unterordner nach Bedarf: `schaltplaene/`, `exploded-views/`, `manuals/`, `teilelisten/`
4. `README.md` im Modellordner mit Modellbezeichnung, Serie, Dokumentnummern
5. Eintrag in [models/README.md](models/README.md) und ggf. [docs/MODELKATALOG.md](docs/MODELKATALOG.md) aktualisieren

### Namenskonvention

- Ordner: `160-35-ET-COMBI` (Schrägstriche → Bindestriche, Großbuchstaben für ET/COMBI/EP)
- Dateien: kleingeschrieben, Bindestriche, ohne Leerzeichen  
  Beispiel: `schaltplan-9347257.jpg`, `handbuch-de.pdf`

## Pull Request

1. Fork des Repositories
2. Branch anlegen, z. B. `add-manual-300-sec`
3. Dateien hinzufügen, README aktualisieren
4. Pull Request mit kurzer Beschreibung: Modell, Dokumenttyp, Quelle (falls bekannt)

## Qualität

- Scans möglichst **300 dpi** oder höher
- Bilder gerade ausrichten, ggf. nachbearbeiten
- Keine urheberrechtlich geschützten aktuellen Metabo-Unterlagen ohne Erlaubnis
- Persönliche Daten in Scans schwärzen

## Fragen

Bei Unsicherheit über Modellzuordnung: Typenschild-Foto mit angeben oder als Issue eröffnen.
