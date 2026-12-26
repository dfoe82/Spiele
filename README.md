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

## Live-Ansicht für Zuschauer (`live.html`)

Im Turnier gibt es oben den Knopf **Live-Ansicht & QR-Code**. Zuschauer scannen den Code und sehen auf dem Handy Spieluhr, laufende Spielstände, Tabellen, Spielplan und K.-o.-Runde. Mit dem Link „Fernseher-Ansicht“ läuft dieselbe Seite als Anzeigetafel auf einem Fernseher oder Beamer, mit QR-Code unten rechts.

Die Daten laufen über Firebase (Google), im kostenlosen Spark-Tarif. Das muss einmalig eingerichtet werden, das dauert etwa 15 Minuten. Ohne Firebase funktioniert nur die **Vorschau** auf demselben Gerät, zum Beispiel auf einem Laptop am Fernseher.

### Firebase einrichten

1. Auf https://console.firebase.google.com mit einem Google-Konto anmelden, **Projekt erstellen**, Name z. B. `spielebuch-live`. Google Analytics wird nicht gebraucht.
2. Links **Authentication** öffnen → **Jetzt starten** → Reiter **Anmeldemethode** → **Anonym** aktivieren und speichern.
3. In Authentication unter **Einstellungen → Autorisierte Domains** die eigene GitHub-Adresse hinzufügen, z. B. `deinname.github.io`.
4. Links **Firestore Database** → **Datenbank erstellen** → Standort `europe-west3 (Frankfurt)` → **Produktionsmodus**.
5. In Firestore den Reiter **Regeln** öffnen, alles ersetzen durch den Block unten und **Veröffentlichen**.
6. Zur **Projektübersicht** → Symbol **</>** (Web-App hinzufügen) → Spitzname eingeben → **App registrieren**. Firebase zeigt jetzt einen Block `firebaseConfig` mit `apiKey`, `authDomain`, `projectId` usw.
7. Diese Werte in `firebase-config.js` eintragen und die Datei zusammen mit `index.html` und `live.html` ins Repository hochladen.

Firestore-Regeln:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /turniere/{code} {
      allow read: if true;
      allow create: if request.auth != null && request.resource.data.owner == request.auth.uid;
      allow update: if request.auth != null && resource.data.owner == request.auth.uid
                    && request.resource.data.owner == request.auth.uid;
      allow delete: if request.auth != null && resource.data.owner == request.auth.uid;
    }
  }
}
```

Lesen darf jeder, der den Link kennt. Schreiben darf nur das Gerät, das die Übertragung gestartet hat. Der `apiKey` in `firebase-config.js` ist bei Firebase kein Geheimnis und darf öffentlich auf GitHub liegen.

### Gut zu wissen

- Jede Änderung im Turnier wird nach einer knappen halben Sekunde übertragen, auch die Spieluhr und Tore, die während der Spieluhr eingetragen werden.
- Das Gerät mit dem Spielebuch braucht Internet. Fällt es kurz aus, werden die Daten beim nächsten Speichern erneut gesendet.
- Der Spark-Tarif erlaubt pro Tag 20.000 Schreib- und 50.000 Lesevorgänge. Ein Turnier mit 50 Zuschauern bleibt deutlich darunter.
- Wechselt das Gerät oder werden die Browserdaten gelöscht, darf es den alten Link nicht mehr ändern. Dann im Fenster **Neuen Link erzeugen** tippen und den neuen QR-Code zeigen.
- **Übertragung beenden** lässt den letzten Stand stehen, Zuschauer sehen dann „Beendet“.
