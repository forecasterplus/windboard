# Windboard

Macht aus einem alten Android-Tablet (ab Android 7) eine Wetteranzeige, die sich zu deinen Zeiten selbst einschaltet.

## Wetter
- Aktuelle Temperatur, gefühlte Temperatur, Wind, Böen und Luftfeuchte
- Vorhersage stündlich für heute und für die nächsten Tage, mit Regenwahrscheinlichkeit
- Regenradar auf der Karte, dazu eine große Uhr mit Datum
- Abends die Temperatur für morgen früh
- Mehrere Orte, das Wettermodell ist pro Ort wählbar

## Display
- Beliebig viele Einschaltzeiten, getrennt für Arbeitstage und freie Tage
- Seiten wechseln automatisch oder per Wischen
- Hoch- und Querformat
- Startet mit dem Tablet und kommt nach einer Pause von selbst wieder nach vorne

## Musik
- Musikleiste für Spotify, Audible, Radio- und Podcast-Apps mit Titel, Cover, Steuerung und Lautstärke
- Bei Hörbüchern und Podcasts springen Vor/Zurück um einstellbare Sekunden
- Feste Startlautstärke am Morgen und beim Verbinden einer Bluetooth-Box, auf Wunsch spielt der Player morgens von selbst los
- Bluetooth-Status mit Gerätename

## Updates
- Die App meldet neue Versionen selbst, installiert wird mit einem Tipp

---

## Installation

Die App gibt es nicht im Play Store. Du installierst sie direkt aus diesem Repository.

1. **APK herunterladen:** Öffne auf dem Tablet im Browser
   [Releases → neueste Version](https://github.com/forecasterplus/windboard/releases/latest)
   und tippe auf **Windboard.apk**.
   Direkter Link zur neuesten Version: https://github.com/forecasterplus/windboard/releases/latest/download/Windboard.apk
2. **Datei öffnen:** Tippe nach dem Download auf die Datei (Benachrichtigung oder Ordner „Downloads“).
3. **Installation aus dieser Quelle erlauben:** Android fragt beim ersten Mal, ob der Browser (bzw. „Eigene Dateien“)
   Apps installieren darf. Tippe auf **Einstellungen**, schalte **Aus dieser Quelle zulassen** ein und gehe zurück.
   Unter Android 7 heißt der Punkt **Unbekannte Quellen** (Einstellungen → Sicherheit/Gerätesicherheit).
4. **Google Play Protect:** Es kann die Meldung kommen, dass Play Protect die App nicht kennt oder blockiert.
   Das liegt daran, dass die App nicht aus dem Play Store kommt und Google den Entwickler nicht geprüft hat –
   nicht an einem Fund in der App. Tippe auf **Weitere Details** und dann auf **Trotzdem installieren**.
   Play Protect bitte **nicht** abschalten, es schützt das Tablet weiter vor anderen Apps.
5. **Installieren** antippen und danach **Öffnen**.

### Spätere Updates
Die App prüft täglich selbst, ob es eine neue Version gibt. Dann erscheint oben **⬆ Update** – antippen,
**Installieren**, fertig. Beim ersten Update fragt Android einmal, ob **Windboard** Apps installieren darf:
erlauben. Von Hand: Einstellungen → Updates → **Jetzt nach Updates suchen**.

## Einrichtung

Die Einstellungen öffnest du über das Zahnrad oben rechts.

1. **Standort (erster Start):** Die App fragt nach dem ungefähren Standort und legt dafür die erste Wetterseite an.
   Lehnst du ab, steht dort ein Beispielort – unter **Quellen** kannst du jederzeit Orte suchen, hinzufügen,
   sortieren und das Wettermodell wählen.
2. **Zeitplan:** Tippe die freien Tage an (die übrigen sind Arbeitstage). Für beide legst du mit
   **+ Zeit hinzufügen** beliebig viele Zeiten fest, z. B. 7:30–9:30 und 17:00–21:00. In diesen Zeiten geht der
   Bildschirm an und bleibt an. Mit **Testen** siehst du gleich, ob das Aufwecken klappt
   (Tablet danach ausschalten und warten).
3. **Start:** **Nach dem Einschalten automatisch starten** einschalten. Wer das Tablet nur als Anzeige nutzt,
   kann die App mit **Als Startbildschirm festlegen** zur Startseite machen; andere Apps gibt es dann über das
   Kachel-Symbol oben.
4. **Musik-Zugriff:** Unter **Musik & Lautstärke** auf **Musik-Zugriff erlauben** tippen und bei
   **Windboard** den Benachrichtigungszugriff einschalten. Nur so sieht die Musikleiste, was gerade läuft.
5. **Standard-Player:** Auswählen, welcher Player bevorzugt wird (es erscheinen nur installierte Apps –
   Spotify, Audible usw. also vorher im Play Store installieren). Auf Wunsch **Morgens automatisch abspielen**
   einschalten: Dann spielt der Player beim ersten Einschalten des Tages los.
6. **Lautstärke:** Start-Lautstärke einstellen und wählen, ob sie morgens und beim Verbinden einer
   Bluetooth-Box gesetzt wird.
7. **Anzeige:** Automatisches Durchwechseln der Seiten, Ausrichtung, Regenradar, Kartenhelligkeit und die
   Anzeige „Morgen früh“ nach Geschmack einstellen.

Tipp: Das Tablet am Ladegerät lassen und keine Bildschirmsperre (PIN/Muster) verwenden, sonst kann die App den
Bildschirm nicht frei einschalten.

## Datenquellen
Wetterdaten: [Open-Meteo.com](https://open-meteo.com) · Radar: [RainViewer](https://www.rainviewer.com) ·
Regen-Vorhersage (Alpenraum): [GeoSphere Austria](https://data.hub.geosphere.at) (CC BY 4.0) ·
Karte: © [OpenStreetMap](https://www.openstreetmap.org/copyright)-Mitwirkende
