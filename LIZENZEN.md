# Lizenzen fremder Bestandteile

Stand: 8. Dezember 2026

**Das Spiel selbst enthält keinen fremden Bestandteil.** Fremd sind nur die Teile der Android-Hülle (Capacitor und was es mitbringt), siehe unten. Die App zeigt sie mit Lizenztext auf der Seite „Lizenzen“ (`js/daten/lizenzen.js`, erzeugt von `tools/lizenzen.mjs`).

- Steinkörper und Steinsatz „Klar“ (42 Bilder, auch die Ziffern) sind selbst gezeichnete Vektorgrafiken (`js/grafik/`). Sie verwenden keine Schrift.
- Die 23 eigenen Aufstellungen sind eigene Entwürfe. Die „Schildkröte“ ist die überlieferte, gemeinfreie Standardform.
- Der Zufallsgenerator „mulberry32“ (Tommy Ettinger) ist ein gemeinfreier Algorithmus und hier selbst umgesetzt. Ebenso der Streuwert FNV-1a (gemeinfrei).
- Als Schrift der Oberfläche dient die Systemschrift des Geräts.
- morry-kern v0.1.4 (Commit 49b2f0c): eigenes Projekt von Morry Studios, ohne eigene Abhängigkeiten. Seine Lizenzseite pflegt er selbst; Steinruhe meldet `lizenzen: []`.
- Werkzeuge: Node.js (nur für Tests und Werkzeuge, wird nicht ausgeliefert, MIT).

## Geprüft und abgelehnt

Steinsatz „Klassisch“ aus lietxia/mahjong_graphic (M+ FONT LICENSE): am 8. Dezember 2026 nicht übernommen, weil die Lizenz nur über zwei Ableitungen belegt ist (I.Mahjong, GL-MahjongTile). Prüfbericht: `docs/klassisch-quelle.md`, Entscheidung: `docs/entscheidungen.md`.

## In der Android-App (ausgeliefert)

Geprüft am 8. Dezember 2026 an den LICENSE-Dateien in node_modules und an `gradlew :app:dependencies`.

| Bestandteil | Version | Lizenz |
|---|---|---|
| Capacitor Core und Android | 8.6.3 | MIT (Drifty Co.) |
| Capacitor-Plugins App, Haptics, Preferences, Share | 8.1.2, 8.0.2, 8.0.1, 8.0.3 | MIT (Ionic) |
| Apache Cordova Android (Rahmen) | 14.0.1 | Apache-2.0 |
| AndroidX (activity, appcompat, core, webkit u. a.) | laut Gradle | Apache-2.0 |
| Kotlin-Standardbibliothek, kotlinx.coroutines | 2.0.21 | Apache-2.0 |
| Guava ListenableFuture | 1.0 | Apache-2.0 |
| JSpecify | laut Gradle | Apache-2.0 |

## Nur Werkzeuge (nicht ausgeliefert)

| Werkzeug | Version | Lizenz |
|---|---|---|
| Vite | 8.4.2 | MIT |
| @capacitor/cli, @capacitor/assets | 8.6.3, 4.0.0 | MIT |
| sharp (über @capacitor/assets, rastert das selbst gezeichnete Symbol) | 0.35.6 | Apache-2.0 |
| Gradle, Android-SDK, JDK 21 | | Apache-2.0 bzw. GPL mit Classpath-Ausnahme (nicht im Paket) |

App-Symbol, Startbild und Menü-Zeichen sind eigene Vektorgrafik (`js/grafik/symbol.js`, Zeichen aus dem eigenen Satz „Klar“).

## Hintergrundbilder (`bilder/`)

Stand 9. Dezember 2026: Alle neun Bilder (Filz, Holz, Schiefer, Papier je hoch und quer, Menü) sind **Texturen aus eigenem Code** (`tools/bilder.mjs`, Rauschen und Verläufe), keine fremde Quelle. Welche Datei woher kommt, steht in `bilder/herkunft.json`.

Sobald Moritz die KI-Bilder nach `bilder/roh/` legt, ersetzt `npm run bilder` die Texturen durch die aufbereiteten Bilder. Dann hier eintragen: Dienst **FLUX.1 [schnell]** (Black Forest Labs, Modellgewichte unter Apache-2.0), Datum der Erzeugung und je Bild die Beschreibung aus `konzepte/05-gestaltung.md`, Abschnitt 5 (Tabelle „Steinruhe“).
