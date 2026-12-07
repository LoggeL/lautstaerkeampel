# Lautstärkeampel

**Live:** https://loggel.github.io/lautstaerkeampel/

Eine Lautstärkeampel für Gruppenarbeitsphasen – als einzelne, statische HTML-Seite.
Sie läuft komplett im Browser: **es wird nichts aufgenommen, gespeichert oder übertragen**.
Aus dem Mikrofonsignal wird nur fortlaufend die momentane Lautstärke berechnet.

## Funktionen

- Ampel Grün / Gelb / Rot im 3D-Look mit großem Text, gut lesbar am Beamer (dunkles oder helles Farbschema)
- **Höllenfeuer-Effekt**: Wird es laut, glüht der Bildschirm bei Gelb, bei Rot lodern Flammen von unten,
  Funken steigen auf und „Zu laut!“ erscheint als Feuerschrift. Pro Lerngruppe abschaltbar (z. B. für Jüngere);
  bei „Bewegung reduzieren“ im Betriebssystem bleibt nur ein ruhiges Glühen
- LED-Pegelanzeige mit Spitzenwert und markierten Grenzen
- **Lerngruppen**: beliebig viele Profile mit eigenen Grenzen, Texten, Empfindlichkeit und Anzeigeoptionen
- **Einmessen**: „Ruhe messen (3 s)“ setzt den Nullpunkt; „Aktuellen Pegel als Gelb-/Rot-Grenze“ übernimmt eine vorgemachte Lautstärke direkt
- **Verzögerungen und Glättung**, damit kurze Spitzen (Lacher, Mäppchen fällt runter) die Ampel nicht sofort umschalten
- Arbeitsphase mit **Countdown** (pausiert automatisch bei 0:00, optional mit Gong) oder hochzählender Laufzeit
- **Auswertung**: Zeitanteile in Grün/Gelb/Rot und wie oft es zu laut war
- Optional: Hinweiston bei Rot, Gesichter in der Ampel (für Jüngere), Pegelanzeige, Zeit, Auswertung
- Vollbild, Bildschirm bleibt an (Wake Lock), Kopfzeile blendet sich während der Phase aus
- Export/Import der Lerngruppen als JSON (z. B. vom eigenen Laptop auf den Klassenraum-PC)
- Testmodus ohne Mikrofon (Lautstärke per Schieberegler) zum Ausprobieren und Vorführen

Tastatur: **Leertaste** = Start/Pause, **F** = Vollbild, **E** = Einstellungen.

## Veröffentlichen (Static Pages)

Die App besteht nur aus `index.html` – keine Abhängigkeiten, kein Build-Schritt.

**Wichtig:** Browser erlauben den Mikrofonzugriff nur über **https://** (oder `localhost`).
Alle üblichen Static-Hosting-Dienste liefern https aus.

### GitHub Pages

1. Neues Repository anlegen, `index.html` (und gern diese README) hochladen.
2. *Settings → Pages → Build and deployment*: Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
3. Nach ein bis zwei Minuten ist die Ampel unter `https://<name>.github.io/<repo>/` erreichbar.

### Andere Anbieter

Netlify, Cloudflare Pages, Codeberg Pages, der Schul-Webspace o. Ä. funktionieren genauso:
`index.html` hochladen, fertig. Auf Netlify geht es sogar per Drag & Drop des Ordners.

### Lokal ausprobieren

```bash
python3 -m http.server 8000
```

Dann `http://localhost:8000` öffnen.

## Hinweise für den Unterricht

- Die Skala 0–100 ist **relativ** und keine Dezibel-Messung. Sie hängt vom Gerät, dem Mikrofon und
  dessen Position ab. Deshalb pro Raum/Gerät einmal „Ruhe messen“ und die Grenzen mit der Klasse einstellen.
- Das Gerät am besten immer an dieselbe Stelle legen (z. B. Pult, Raummitte) – nicht direkt neben eine Gruppe.
- Die Einstellungen werden im `localStorage` des jeweiligen Browsers gespeichert. Im privaten Modus
  oder nach dem Löschen der Browserdaten sind sie weg – dann hilft der Export.
- Auf sehr schwachen Rechnern kann der Feuer-Effekt ruckeln – dann in den Einstellungen abschalten.
- Unterstützt werden aktuelle Versionen von Chrome, Edge, Firefox und Safari (auch iPad).
- Der Browser zeigt während der Messung das übliche Mikrofon-Symbol. Bei „Pause“ wird das Mikrofon
  freigegeben.

## Datenschutz

Es gibt keinen Server-Anteil, keine Analyse-Skripte, keine Cookies und keine externen Schriften.
Das Audiosignal verlässt das Gerät nicht und wird nicht gespeichert; berechnet wird nur ein Pegelwert.
