# Bei VanguardMod media mitmachen

**English:** [CONTRIBUTING.md](CONTRIBUTING.md)

Die allgemeinen Regeln (Ablauf, Conventional Commits, Changelog,
Englisch + Deutsch, Bug-Reports, Sicherheit) stehen im
[Leitfaden der Organisation](https://github.com/vanguardmod/.github/blob/main/CONTRIBUTING.de.md).
Diese Datei ergänzt, was in diesem Repository besonders ist.

## Bevor du Bilder einreichst

Die Medien hier sind **nicht offen lizenziert** (siehe
[Copyright](README.md#copyright)). Bevor du eigene Screenshots
einreichst, **eröffne zuerst ein Issue** und beschreib, was du
beitragen willst; das Projekt entscheidet im Einzelfall, ob und wie es
sie nutzen kann.

## Screenshot hinzufügen oder ersetzen

1. Leg ihn in den passenden Ordner (`hitboxes/`, `fun-modes/`, `menus/`,
   `console/`, `config-builder/`, `website/`).
2. Nenn ihn `<thema>-<detail>[-de].png`, klein, mit Bindestrichen;
   `-de` markiert eine Variante mit deutscher Oberfläche. Text im Bild?
   Liefere die englische **und** die deutsche Variante, wo die
   Oberfläche beide hat.
3. PNG, 1280x720 für Ingame-Shots, außer ein Ausschnitt ist klarer.
4. Trag eine Zeile in die `INDEX.md` des Ordners ein: Datei, was zu
   sehen ist, Mod-Version, Map, relevante Cvars, Datum, damit sich der
   Shot nachstellen lässt.
5. **Keine Spielernamen** außer Test-Bots / `VGTester`, **keine
   IP-Adressen, keine GUIDs**, keine Passwörter oder rcon-Passwörter im
   Bild (Konsole und Scoreboard prüfen).
6. Trag eine Zeile unter `[Unreleased]` in [CHANGELOG.md](CHANGELOG.md)
   ein.
7. Nutzt das Handbuch das Bild, braucht das Repository
   [docs](https://github.com/vanguardmod/docs) eine passende Änderung:
   es kopiert Bilder in seinen eigenen Ordner `images/`.

Hier gibt es keinen Build und keine CI; ein Maintainer prüft die Bilder
mit dem Auge.
