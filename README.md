# Spielebuch

Punkteblock für Kniffel, Rummikub, Minigolf und Wikingerschach – mit Historie und Statistik.
Eine einzige Datei (`index.html`), keine Installation, keine Server. Die Daten bleiben im Browser des jeweiligen Geräts.

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, z. B. `spielebuch` (öffentlich).
2. **Add file → Upload files** → `index.html` (und diese README) hochladen → **Commit changes**.
3. **Settings → Pages** → bei *Source* „Deploy from a branch“, Branch `main`, Ordner `/ (root)` → **Save**.
4. Nach 1–2 Minuten ist die App erreichbar unter `https://<dein-benutzername>.github.io/spielebuch/`.

Auf dem iPhone: Seite in Safari öffnen → Teilen → **Zum Home-Bildschirm**. Dann startet sie wie eine App.

## Rummikub online (`rummi.html`)

1 gegen 1 live, jeder am eigenen Gerät. `rummi.html` einfach mit ins Repository hochladen – erreichbar über die Kachel auf der Startseite.

- Einer tippt **Spiel erstellen** und teilt den Link (oder den 4-stelligen Code).
- Der andere öffnet den Link und tippt **Mitspielen**.
- Die Verbindung läuft direkt zwischen den Geräten (WebRTC über den kostenlosen PeerJS-Dienst). Beide müssen gleichzeitig online sein. Lädt jemand neu, verbindet sich das Spiel von selbst wieder.
- Ergebnisse landen automatisch in der Spielebuch-Historie beider Geräte.

## Daten

- Gespeichert wird im Browser (localStorage) – pro Gerät und Browser getrennt.
- Unter **Historie → Sicherung** lässt sich alles als JSON exportieren und auf einem anderen Gerät wieder importieren.

## Turnierplaner (in `index.html`)

Über die Kachel „Turnierplaner“ auf der Startseite. Vorlagen für Fußball (Kleinfeld, Halle, Großfeld, Kinderturnier, Funino), FIFA, Dart und Sonstiges.

- Modi: Jeder gegen jeden (optional mit Rückrunde), Gruppen + K.-o., reines K.-o.-System mit Freilosen
- Einstellbar: Anzahl Gruppen, wie viele pro Gruppe weiterkommen, Spiel um Platz 3, Anzahl Felder/Konsolen/Boards, Spielzeit, Pause, Beginn, Punkte
- Automatischer Zeitplan mit Uhrzeit und Feld, Tabellen, K.-o.-Baum
- Spieluhr je Runde: Countdown, Signal bei 60 Sekunden, Piepen in den letzten 10 Sekunden, Abpfiff
- Turniere werden mit exportiert und importiert (Historie → Sicherung)
