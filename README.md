# Show-Buzzer

Kleine Handy-App (Webseite) für einen selbstgebauten 2-Taster-Buzzer (Pro Micro, ATmega32U4),
z. B. für das Brettspiel „Wer stiehlt mir die Show?“.

- Zeigt groß an, welcher Taster zuerst gedrückt wurde (Spieler 1 grün, Spieler 2 blau), mit Ton und Vibration.
- **Zurücksetzen** schickt dem Buzzer ein `N` über USB, dann leuchten seine LEDs wieder gelb.
- Hält jemand beide Taster 1 Sekunde, geht die App von selbst mit zurück.
- **Automatisch zurück**: nach 5–30 s (Standard 10 s) mit Countdown, oder aus.
- Ein einmal erlaubter Buzzer wird beim Öffnen und beim Anstecken von selbst verbunden.
- „Technik (bei Problemen)“ unten zeigt jeden Verbindungsschritt und was der Buzzer meldet.
- Töne: Klassischer Buzzer, Gameshow-Ding, Hupe, Fanfare, Laser, Boing, Zufällig oder Aus.
  Alle werden im Handy erzeugt (Web Audio), es gibt keine Tondateien.
- Läuft nach dem ersten Öffnen auch ohne Internet (Service Worker).

## Benutzen (Android, Chrome)

1. https://pappamap70-dot.github.io/show-buzzer/ in Chrome öffnen, ⋮ → „Zum Startbildschirm hinzufügen“.
2. Buzzer per USB-OTG-Kabel ans Handy stecken.
3. In der App „Buzzer verbinden“ tippen, den Buzzer auswählen und die Nachfrage zum USB-Zugriff erlauben.
   Geht das Zurücksetzen nicht: Text unter den Knöpfen und „Technik (bei Problemen)“ ansehen.

Ohne Verbindung zeigt die App trotzdem an, wer zuerst war, weil der Buzzer wie eine Tastatur
`a` bzw. `l` tippt. Zurücksetzen geht dann nur am Buzzer selbst (beide Taster 1 Sekunde halten).

## Technik

- Android: WebUSB mit kleinem eigenem CDC-ACM-Treiber (9600 Baud, DTR an, alles Empfangene wird gelesen).
- PC-Chrome: Web Serial.
- Die Firmware des Buzzers bleibt unverändert: Sie nimmt `N` an und meldet „Spieler X zuerst …“
  bzw. „Neue Runde …“.
- Dateien: `index.html` (alles in einer Datei), `manifest.webmanifest`, `sw.js`, `icon.svg`.
- Version steht unten rechts in der App und in `index.html` (`#version`).
