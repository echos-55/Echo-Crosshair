<p align="center">
  <img src="docs/logo.png" width="128" alt="Echo Crosshair Logo">
</p>

<h1 align="center">Echo Crosshair</h1>

<p align="center">
  <b>Frei gestaltbares Fadenkreuz-Overlay für Windows</b><br>
  Klick-durchlässig · globaler Hotkey · Profile · Vorlagen · eigenes Farbschema
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download (neueste Version)</b></a>
</p>

---

## Vorschau

<p align="center">
  <img src="docs/screenshot-main.png" alt="Echo Crosshair – Crosshair-Editor mit Live-Vorschau" width="900">
</p>

<p align="center">
  <img src="docs/screenshot-sens.png" alt="Echo Sens – Sensitivity-Umrechner" width="445">
  <img src="docs/screenshot-mouse.png" alt="Maus-Test – Polling-Rate und Klick-Test" width="445">
</p>

<p align="center">
  <img src="docs/screenshot-loader.png" alt="Echo Crosshair – Lade-Screen" width="300">
</p>

## Was ist Echo Crosshair?

Echo Crosshair legt ein eigenes Fadenkreuz als durchsichtiges Fenster über deinen Bildschirm – zum Beispiel für Spiele ohne (gutes) Fadenkreuz. Das Overlay ist **klick-durchlässig** und lässt sich jederzeit per Hotkey ein- und ausblenden.

> **Kein Cheat:** Echo Crosshair greift **nicht** in Spiele ein – kein Auslesen von Spielspeicher, keine Eingabe-Automatisierung, keine DLL-Injection. Es ist ein normales Windows-Fenster, das über anderen Programmen liegt.

## Module

| Modul | Was es kann |
|---|---|
| 🎯 **Crosshair** | Fadenkreuz-Overlay gestalten – Formen, Farben, Vorlagen, Profile |
| 📐 **Echo Sens** | Sensitivity zwischen CS2, Valorant, Apex, Overwatch 2, CoD, TF2 und Quake umrechnen – inkl. cm/360° und eDPI |
| 🖱️ **Maus-Test** | Polling-Rate live messen, Klick-/Tasten-Test, Klicks pro Sekunde, Doppelklick-Defekt-Erkennung, Scrollrad-Test |

## Funktionen

- 🎯 **10 Fadenkreuz-Formen** – Kreuz, Kreuz + Punkt, Punkt, Kreis, Plus, X, T, Diamant, Quadrat, Klammern
- 🎨 **Eigenes Farbschema** – Farbwähler mit Farbton/Sättigung/Helligkeit, Vorgaben und Hex-Eingabe, eigene Umrandungsfarbe
- ⚡ **8 Vorlagen** – ein Klick übernimmt ein komplettes Design
- 📐 **Feineinstellung** – Größe, Dicke, Lücke, Deckkraft, Versatz, Monitor-Auswahl
- 👁️ **Live-Vorschau** – mit verschiedenen Hintergründen (Raster, Dunkel, Hell, Spiel-Szene) und Zoom
- 🗂️ **Profile** – beliebig viele Profile anlegen, umbenennen, teilen (Datei oder Text-Code)
- ⌨️ **Globaler Hotkey** – Standard `Strg + Alt + X`, frei änderbar
- 🖼️ **Backcover** – Gaming-Hintergründe für die App oder eigenes Bild
- 🕒 **Extras** – Uhr & Sitzungszeit im Overlay, Pausen-Erinnerung, Autostart mit Windows
- 🔄 **Automatische Updates** – neue Versionen werden erkannt, geprüft (SHA-256) und mit einem Klick installiert
- 💾 **Eigener Speicherort** – z. B. OneDrive-Ordner, um Profile auf mehreren PCs zu nutzen

## Installation

1. Unter **[Releases](../../releases/latest)** die Datei `EchoCrosshair-Setup-x.y.z.exe` herunterladen.
2. Setup starten und den Anweisungen folgen (keine Admin-Rechte nötig).
3. Fertig – Echo Crosshair findest du im Startmenü und als Symbol unten rechts im Tray.

Alternativ gibt es eine **portable Version** als ZIP (entpacken und `EchoCrosshair.exe` starten).

### Windows-Warnung „Der Computer wurde durch Windows geschützt“

Die Datei ist (noch) nicht digital signiert, deshalb zeigt Windows SmartScreen beim ersten Start eine Warnung. Klicke auf **„Weitere Informationen“ → „Trotzdem ausführen“**.

## Bedienung

| Aktion | So geht's |
|---|---|
| Fadenkreuz ein-/ausblenden | `Strg + Alt + X` (änderbar) |
| Einstellungen öffnen | Doppelklick auf das Tray-Symbol |
| App beenden | Rechtsklick auf das Tray-Symbol → *Beenden* |
| Profil teilen | Einstellungen → *Extras* → *Code kopieren* |

## Häufige Fragen

**Das Fadenkreuz ist im Spiel nicht sichtbar.**
Stelle das Spiel auf **„Fenster“** oder **„Randloses Vollbild / Borderless“**. Im exklusiven Vollbildmodus können normale Fenster nicht über dem Spiel angezeigt werden.

**Kann ich deswegen gebannt werden?**
Echo Crosshair verändert keine Spieldateien und greift nicht in Spiele ein. Einige Wettkampf-Spiele und Turniere **verbieten externe Fadenkreuze aber in ihren Regeln** – prüfe bitte die Regeln deines Spiels, bevor du das Overlay dort verwendest.

**Wo werden meine Profile gespeichert?**
Standardmäßig unter `%AppData%\EchoCrosshair`. Den Ordner kannst du in den Einstellungen unter *Speicherort* ändern. Bei einer Deinstallation bleiben deine Profile erhalten.

## Systemanforderungen

- Windows 10 oder 11 (64-Bit)
- Keine weitere Installation nötig (.NET ist eingebaut)

## Lizenz

Echo Crosshair ist **kostenlose, proprietäre Software** – der Quellcode ist nicht öffentlich.
Download und private Nutzung sind erlaubt, Weiterverkauf, veränderte Weitergabe und Rückentwicklung nicht.
Details: [LICENSE.txt](LICENSE.txt)

© 2026 Echo Crosshair. Alle Rechte vorbehalten.
