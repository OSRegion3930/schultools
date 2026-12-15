# Anleitung: Schultools auf GitHub Pages veröffentlichen

Dieses Paket enthält zwei Werkzeuge, die automatisch miteinander verbunden sind:

| Ordner | Inhalt |
|---|---|
| `planung/` | Planungsassistent (Lehrplan 21 Wallis, Planungshilfen, Ferienplan Visp) |
| `klassenbildschirm/` | Klassenbildschirm mit dem Element «Lektion» |
| `index.html` | Startseite mit beiden Werkzeugen |
| `fonts/`, `lib/` | Schriften und Bibliotheken lokal – es werden keine externen Dienste geladen |

## Warum die Verbindung ohne Export funktioniert

Beide Werkzeuge laufen unter derselben Adresse (z. B. `https://BENUTZERNAME.github.io/…`). Browser teilen den lokalen Speicher pro Adresse. Der Planungsassistent legt die Lektionen dort ab, der Klassenbildschirm liest sie direkt. Bedingung: **gleiches Gerät und gleicher Browser**.

## 1. Repository anlegen

1. Auf github.com anmelden → oben rechts **+** → **New repository**.
2. Name, z. B. `schultools`. Sichtbarkeit **Public** (GitHub Pages ist bei Gratiskonten nur für öffentliche Repositories verfügbar).
3. **Create repository**.

## 2. Dateien hochladen

1. ZIP-Datei auf dem Computer entpacken.
2. Im neuen Repository auf **uploading an existing file** klicken.
3. Den **Inhalt** des Ordners `schultools` (nicht den Ordner selbst und nicht die ZIP-Datei) ins Browserfenster ziehen. Die Ordner `planung`, `klassenbildschirm` und `fonts` müssen dabei mitkommen.
   - Hinweis macOS: Die Datei `.nojekyll` ist im Finder unsichtbar (Cmd + Shift + . zeigt sie). Sie ist nicht zwingend nötig.
4. Unten **Commit changes**.

## 3. GitHub Pages einschalten

1. Im Repository **Settings** → links **Pages**.
2. Bei **Source**: **Deploy from a branch**, Branch **main**, Ordner **/ (root)** → **Save**.
3. Nach 1–2 Minuten erscheint oben die Adresse, z. B. `https://BENUTZERNAME.github.io/schultools/`.

Direkte Links für Lehrpersonen:

- Planungsassistent: `https://BENUTZERNAME.github.io/schultools/planung/`
- Klassenbildschirm: `https://BENUTZERNAME.github.io/schultools/klassenbildschirm/`

## Falls der Klassenbildschirm schon in einem eigenen Repository liegt

- Alle Repositories eines GitHub-Kontos laufen unter derselben Adresse `BENUTZERNAME.github.io`. Die Verbindung funktioniert deshalb auch über zwei Repositories hinweg – sofern beide Teile aus **diesem** Paket stammen.
- Einfachster Weg: im bestehenden Repository die alte `index.html` durch `klassenbildschirm/index.html` aus diesem Paket ersetzen und den Ordner `lib/` mit hochladen; `fonts/lexend.css` und die Lexend-Schriften gehören dann in einen Ordner `fonts/` eine Ebene höher – oder den Pfad `../fonts/` in der `index.html` auf `fonts/` ändern.
- Übersichtlicher bleibt es, wenn beide Werkzeuge im gleichen Repository liegen (dieses Paket).

## Aktualisieren

Neue Version: geänderte Dateien im Repository über **Add file → Upload files** erneut hochladen und committen. Die Daten der Lehrpersonen bleiben dabei erhalten, weil sie im Browser liegen, nicht auf GitHub.

## Wichtig zu wissen

- **KI-Erstellung:** Innerhalb von Claude schreibt der Planungsassistent die Planung selbst. Auf GitHub gibt es keine eingebaute KI. Stattdessen erzeugt das Tool einen fertigen Auftrag zum Kopieren in einen erlaubten KI-Chat (z. B. Microsoft Copilot mit dem Schulkonto). Die Antwort wird zurück ins Tool eingefügt und automatisch zur Planung verarbeitet.
- **Datenspeicherung:** Alles bleibt lokal im Browser. Browserdaten löschen = Planungen weg. Regelmässig unter **Schuljahr einrichten → Alles sichern** eine Sicherungsdatei erstellen (z. B. in OneDrive ablegen).
- **Gerätewechsel:** Sicherung auf Gerät A erstellen, auf Gerät B unter **Schuljahr einrichten → Sicherung oder Planung laden** einlesen. Alternativ im Klassenbildschirm im Element «Lektion» über «Import» eine Datei aus «Für Klassenbildschirm» laden.
- **Öffentliches Repository:** Der Quellcode, die aufbereiteten Lehrplandaten und die Inhalte der Planungshilfen sind öffentlich einsehbar. Vor der Veröffentlichung die Rechte klären (Lehrplan 21: D-EDK; Planungshilfen: Fachberatung bzw. Dienststelle für Unterrichtswesen). Persönliche Daten von Schülerinnen und Schülern gehören nicht ins Repository.
