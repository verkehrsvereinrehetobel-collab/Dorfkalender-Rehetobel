# Technik in Kürze

- Webseite: `index.html`, `css/`, `js/` (liest die veröffentlichte CSV des Blatts «Kalender», Link in `js/config.js`),
  `data/anlaesse.js` (nur Beispieldaten, wenn kein CSV-Link), `entscheid.html` (Prüfseite).
- Google-Konto des Vereins: verkehrsverein.rehetobel@gmail.com (Formular, Tabelle, Apps Script). Unabhängig von info@.
- Tabelle: Blatt «Formularantworten 1» (alle Meldungen; Spalten Freigegeben, Begründung, Mail-Status, ID verwaltet das Programm),
  Blatt «Kalender» = `FILTER` der Formularantworten mit Freigegeben = «ja», ohne Kontaktspalten, als CSV veröffentlicht.
  Das Programm findet Spalten über ihre **Überschriften**, nicht über die Position.
- Web-App (Apps Script, Ausführen als «Ich», Zugriff «Jeder») – URL steht in `Mails.gs` (`WEB_APP_URL`) und `entscheid.html` (`API`).
  Die Prüfseite ruft sie mit `credentials: "omit"` auf (ohne Google-Anmeldung).

## Bekannte Stolpersteine

- **Mehrere Google-Konten im Browser** → «Datei kann derzeit nicht geöffnet werden» (Apps Script und Web-App).
  Lösung: privates Fenster nur mit dem Vereinskonto; Prüf-Knöpfe laufen über `entscheid.html`.
- **Bereitstellungen:** immer «Bereitstellungen verwalten → Bearbeiten → Neue Version», nie «Neue Bereitstellung» (neue URL).
- **Neues Gmail-Konto:** Mails landen anfangs bei strengen Systemen im Spam; Weiterleitung liess sich nicht bestätigen.
- **Datum/Zeit aus Google** kommen im CSV teils als Zahlen (z. B. 46329 = 3.11.2026) – `js/datenquelle.js` rechnet um.
- **Google aktualisiert** die veröffentlichte CSV erst nach einigen Minuten.
