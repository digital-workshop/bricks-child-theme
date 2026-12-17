# Changelog

Alle wichtigen Änderungen am Theme. Ältere Versionen (vor 1.0) sind auf der [Releases-Seite](https://github.com/digital-workshop/bricks-child-theme/releases) dokumentiert.

## [1.1.6] – 2026-12-17

### Behoben

- **Theme-Update über GitHub:** Das Theme behält bei Updates seinen Ordnernamen. Bisher landete jede Version in einem neuen Ordner (z. B. `digital-workshop-bricks-child-theme-a97bf13`), und WordPress musste das aktive Theme umstellen. Hat ein Sicherheits-Plugin wie NinjaFirewall das blockiert, zeigte die Seite auf einen gelöschten Ordner. Updates holen jetzt außerdem immer das fertige Release-Zip.

## [1.1.5] – 2026-12-16

### Behoben

- **Bild wiederherstellen:** Die neu erzeugten Vorschaugrößen des Originals werden nicht mehr gleich wieder gelöscht. Entfernt werden jetzt nur die WebP/AVIF-Dateien.

## [1.1.4] – 2026-12-16

### Behoben

- **Automatische Bildoptimierung:** Bei neuen Uploads entstehen jetzt auch die Vorschaugrößen in WebP bzw. AVIF, und große Bilder fallen nicht mehr auf JPG/PNG zurück. Hochformat-Fotos vom Handy werden richtig gedreht. Früher hochgeladene Bilder ändern sich dadurch nicht.

## [1.1.3] – 2026-11-24

### Geändert

- **Branding „DW“ statt „SNN“:** Sichtbare Bezeichnungen heißen jetzt „DW“, z. B. der Menüpunkt „DW Settings“ (sofern kein eigener Titel gespeichert ist), die Dynamic-Data-Gruppe im Bricks-Builder und die Repeater-Labels. Interne Namen bleiben unverändert, bestehende Seiten funktionieren weiter.

## [1.1.2] – 2026-11-24

### Neu

- **Analytics komplett abschaltbar:** Neuer Hauptschalter „Analytics-Modul“ in den Analytics-Einstellungen. Ist er aus, werden weder Seitenaufrufe noch Link-Klicks erfasst und der Menüpunkt „Analytics“ ist ausgeblendet. Gespeicherte Daten bleiben erhalten.

## [1.1.1] – 2026-11-06

### Behoben

- **Analytics zählt weniger Bots:** Seitenaufrufe werden jetzt erst gezählt, wenn die Seite im Browser geladen ist (kleines JavaScript im Footer). Bots, die kein JavaScript ausführen, zählen nicht mehr. 404-Seiten werden ebenfalls nicht mehr gezählt. Das wirkt auch hinter einem Seiten-Cache. Bereits gespeicherte Zahlen bleiben unverändert.

## [1.1.0] – 2026-11-06

### Neu

- **Link-Klicks im Analytics** statt Track The Click. Neue Karte „Link-Klicks“ auf der Analytics-Seite: Diagramm pro Tag und Tabelle mit Link-URL, Anchor, Seite und Klicks.
  - Zählt Klicks auf Links, auch `tel:`, `mailto:` und WhatsApp.
  - Filter nach Gerät: Desktop (über 1024 px), Tablet (768–1024 px), Mobil (unter 768 px). Gemessen wird die Browserbreite beim Klick.
  - Links auf die eigene Domain werden ausgeblendet. Weitere Domains trägst du in den Analytics-Einstellungen ein.
  - Bots, ausgeschlossene Rollen und IPs sowie die Aufbewahrungsdauer gelten wie bei den Seitenaufrufen.
- **KI-Verbindung (MCP)** statt Easy MCP AI. Unter *SNN Settings → KI-Verbindung (MCP)* kannst du Claude mit der Seite verbinden (claude.ai, Desktop-App, Claude Code).
  - Standardmäßig aus. Die Server-URL ist `https://deine-seite/dw-mcp`.
  - Anmeldung per OAuth mit „Erlauben“-Seite. Nur Benutzer, die du anhakst, dürfen eine Verbindung erlauben.
  - Nur Claude darf sich anmelden (claude.ai, claude.com, localhost).
  - Jedes Tool hat einen eigenen Schalter. Neue Tools (z. B. nach einem Plugin-Update) sind erst mal aus.
  - Tools für Beiträge, Seiten, eigene Inhaltstypen, Medien, Kategorien/Tags, Menüs, Kommentare, ACF-Felder und Bricks-Layouts (nur lesen). Dazu alle Fähigkeiten, die SEOPress selbst mitbringt.
  - Immer gesperrt: Plugins, Themes, Benutzer und Rollen, Einstellungen, Dateien und Code. Löschen verschiebt nur in den Papierkorb.
  - Verbindungen enden nach 30 Tagen ohne Nutzung. Jede Verbindung lässt sich einzeln trennen.
  - Jede Aktion der KI landet in einem Protokoll (90 Tage).
  - Die KI kann die globalen SEOPress-Einstellungen ändern: Titel & Metas, Social Media und Sitemaps. Das geht nur mit Admin-Rechten. Instant Indexing und Analytics bleiben gesperrt.

### Behoben

- **Analytics:** Die Reihenfolge der Karten und das Einklappen werden jetzt gespeichert. Vorher sprangen die Karten bei jedem Laden zurück.

## [1.0.1] – 2026-10-20

### Behoben

- **Theme-Aktivierung:** Beim Aktivieren des Themes kam ein Fatal Error (`Call to undefined function wp_tempnam()`). Die Code Snippets laden die nötige WordPress-Datei jetzt selbst.

## [1.0] – 2026-10-09

Mit diesem Release ist das Theme stabil. Die eigenen Funktionen ersetzen jetzt mehrere Plugins:

- **Analytics** statt Independent Analytics: Seitenaufrufe, Besucher, Top-Seiten, Referrer, Social-Media-Traffic, Markierungen im Diagramm und Import der alten IAWP-Daten
- **Weiterleitungen & 404-Log** statt Redirection
- **Code Snippets** statt FluentSnippets

### Neu

- **Analytics: Wer darf die Statistiken sehen.** Unter *SNN Settings → Analytics* legst du jetzt fest, welche Benutzerrollen das Analytics-Dashboard öffnen dürfen.
  - Administratoren haben immer Zugriff.
  - Einstellungen ändern sowie Markierungen hinzufügen oder löschen dürfen weiterhin nur Administratoren.
  - Ohne Änderung der Einstellung bleibt alles wie bisher, also nur Administratoren.

[1.1.0]: https://github.com/digital-workshop/bricks-child-theme/releases/tag/v1.1.0
[1.0.1]: https://github.com/digital-workshop/bricks-child-theme/releases/tag/v1.0.1
[1.0]: https://github.com/digital-workshop/bricks-child-theme/releases/tag/v1.0
