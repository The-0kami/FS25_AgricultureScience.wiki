# Installation – Agriculture Science (LS25)

> **Aktueller Stand: 15.11.2026 · Release in Vorbereitung.** Es gibt noch keine veröffentlichten GitHub-Release-Assets. Diese Anleitung beschreibt die drei geprüften lokalen Release-Kandidaten; die endgültige Freigabe und MP-/Dedi-Prüfungen sind noch offen.

## Pakete

| Datei | Modul | Version |
|---|---|---|
| `FS25_APS_AgricultureScience.zip` | **A.P.S.**, einschließlich A.S.S. | 1.0.0.0 |
| `FS25_SmartGate_AgricultureScience.zip` | **L.E.G.S.** | 1.0.0.0 |
| `FS25_NECK_AgricultureScience.zip` | **N.E.C.K.** | 0.1.0.0 |

**AutoDrive separat installieren:** A.P.S. und N.E.C.K. deklarieren `FS25_AutoDrive` in der jeweiligen `modDesc.xml` als notwendige Abhängigkeit. Die verwendete Referenz ist AutoDrive **3.0.1.4**, nicht eine bestätigte Mindestversion. L.E.G.S. kann eigenständig genutzt werden. A.S.S.-Servicefunktionen setzen A.P.S. **und** L.E.G.S. voraus. Courseplay ist optional.

## Neuinstallation

1. LS25 vollständig beenden; Spielstand und Mods sichern.
2. Nach Freigabe die gewünschten **einzelnen Mod-ZIPs** von [GitHub Releases](https://github.com/The-0kami/FS25_AgricultureScience/releases) herunterladen. Das automatisch erzeugte GitHub-Quellcode-ZIP ist **keine Spielmod**.
3. Ein optionales äußeres *Complete*-ZIP zuerst entpacken. Die **inneren Mod-ZIPs nicht entpacken**.
4. Die einzelnen ZIPs unverändert in den aktiven LS25-Modordner kopieren. Alte oder doppelte Installationen entfernen.
5. AutoDrive separat bereitstellen, benötigte Mods im Spielstand aktivieren, Menü und Funktionen prüfen.

### Modulauswahl im Spiel

*Codebasierte GUI-Vorschau mit Beispieldaten.*

**Alle drei Modpakete sind geladen**

![Alle drei Modpakete sind geladen.](https://raw.githubusercontent.com/The-0kami/FS25_AgricultureScience/6b55c3f74061e598761a8445a496a8771b3515a0/docs/assets/ui/v2/settings/de/overview_all.png)

**N.E.C.K. ist in dieser Spielsitzung nicht geladen**

![N.E.C.K. ist in dieser Spielsitzung nicht geladen.](https://raw.githubusercontent.com/The-0kami/FS25_AgricultureScience/6b55c3f74061e598761a8445a496a8771b3515a0/docs/assets/ui/v2/settings/de/overview_without_neck.png)

[Grundlagen und Deep Dive im UI-Katalog](https://github.com/The-0kami/FS25_AgricultureScience/blob/6b55c3f74061e598761a8445a496a8771b3515a0/docs/UI_CATALOG.md#aktueller-bildsatz--current-image-set)

## Updates und Server

Vor Updates zusätzlich die bisherige `smartGate.xml` und AutoDrive-Ziele sichern. Für ältere LEGS-Service-Bays mit numerischen AD-Zielen kann eine erneute Auswahl des Ziels nötig sein: [Migrationshinweise](https://github.com/The-0kami/FS25_AgricultureScience/blob/6b55c3f74061e598761a8445a496a8771b3515a0/docs/de/MIGRATION_AD_TARGETS.md). Für MP/Dedi müssen Clients und Server **bytegleiche Mod-ZIPs** einsetzen; Prüfsummen statt nur Versionsnummern vergleichen. Der vollständige aktuelle End-to-End-Test auf Dedicated Servern ist noch nicht abgeschlossen.

## Einrichten und Hilfe

[A.P.S.-Tutorial](https://github.com/The-0kami/FS25_AgricultureScience/wiki/APS-DE) · [A.S.S.-Tutorial](https://github.com/The-0kami/FS25_AgricultureScience/wiki/ASS-DE) · [L.E.G.S.-Tutorial](https://github.com/The-0kami/FS25_AgricultureScience/wiki/LEGS-DE) · [Fehlerdiagnose](https://github.com/The-0kami/FS25_AgricultureScience/blob/6b55c3f74061e598761a8445a496a8771b3515a0/docs/de/TROUBLESHOOTING.md) · [Kompatibilität](https://github.com/The-0kami/FS25_AgricultureScience/blob/6b55c3f74061e598761a8445a496a8771b3515a0/docs/COMPATIBILITY.md)

**Hinweis zu älteren Illustrationen:** Die am 29.10.2026 erzeugten UI-Bilder sind codebasierte Vorschauen und keine Ingame-Screenshots. Die neuen DE/EN-GUI-Vorschauen vom 15.11.2026 werden separat für die GitHub-Dokumentation vorbereitet.
