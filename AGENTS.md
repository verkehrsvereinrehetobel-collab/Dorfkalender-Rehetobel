# AGENTS.md

Startdatei für jeden Chat in diesem Repo.

## 0. Zuerst (Pflicht, vor der ersten Sachantwort)

1. Dieses Repo ist öffentlich. Hier steht nichts Persönliches und keine kontoweite Regel.
2. Chat im Konto von Jonas: zusätzlich mercilessmarshmallow/Zentral mit add_repo anhängen, flach klonen und **KONTO.md** darin lesen und befolgen. In der ersten Antwort nennen: «KONTO.md, Stand JJJJ-MM-TT, gelesen». Klappt das nicht: nur lesen, nichts ändern, Jonas melden.
3. Alle anderen: Es gilt nur diese Datei. Das zentrale Repo ist privat und wird nicht gesucht.
4. Nie in dieses Repo: Personendaten, Mailadressen, Pfade auf Geräten, Inhalt aus Zentral.

## 1. Das Projekt

Öffentlicher Veranstaltungskalender fürs ganze Dorf Rehetobel, betrieben vom Verkehrsverein Rehetobel (VVR).
Diese Ablage ist **öffentlich** (GitHub Pages) und der **einzige Ort** für alles rund um den Dorfkalender.
Die interne Vorstandsarbeit des VVR (Protokolle, HV-Vorbereitung usw.) liegt in einer anderen, privaten Ablage
und hat hier nichts zu suchen.

## 2. Wo was liegt (nur bei Bedarf lesen)

Zu Beginn lesen:
1. [STAND.md](STAND.md) – was läuft, was gebaut, was offen ist.
2. [KONZEPT.md](KONZEPT.md) – der Plan (Jahresablauf, Mails, Formular, Grundsätze).
3. [ENTSCHEIDE.md](ENTSCHEIDE.md) – was schon entschieden ist. Nicht neu aufrollen.

| Aufgabe | Datei |
|---|---|
| Technik, Stolpersteine | docs/technik.md |
| Anleitungen für die Projektleitung | anleitungen/ |
| Tests | tests/test.js, tests/anschauen.js |

## 3. Projektregeln

- Chattitel: «📅 Dorfkalender · <Thema>».
- Fragen und Schritte: Erst die ganze Lösung erklären (was, warum, was die Projektleitung tun muss, was unsicher ist), erst nach ihrem Okay Schritte geben. Schritte **einzeln** geben, die Projektleitung antwortet mit «ok».
- **Nicht raten.** Bei einem Fehler zuerst die Ursache klären (z. B. Apps Script → «Ausführungen»), dann handeln.
- Ziel der Projektleitung: alles Wichtige **mit einem Tipp in der Gmail-App**, ohne Computer. Aufgaben am PC bündeln.

### Ideen und Entscheide festhalten
- Neue Idee oder neuer Wunsch → in KONZEPT.md einordnen (mit 📋 geplant), Auswirkungen auf Bestehendes nennen.
- Entscheid → in ENTSCHEIDE.md mit Datum und Grund (neueste zuoberst).
- Am Ende jeder Arbeit STAND.md nachführen.

### Datenschutz (Ablage ist öffentlich!)
- **Keine** privaten Mailadressen, Telefonnummern oder Namen von Kontaktpersonen in irgendeiner Datei
  (auch nicht in Programm, Tests, Commit-Nachrichten). Erlaubt: verkehrsverein.rehetobel@gmail.com, Namen von Vereinen.
- Private Adressen für Prüf-Mails nur in der Apps-Script-Skripteigenschaft `PRUEF_MAILS_AUCH_AN`.
- Inhalte der Google-Tabelle (Meldungen mit Kontaktdaten) nie in die Ablage kopieren.

### Vor jeder Änderung veröffentlichen
1. `node tests/test.js` – muss «Alle Prüfungen bestanden» melden. Neue Funktionen → Test ergänzen.
2. Subagent **`kalender-pruefer`** einsetzen und sein Ergebnis berücksichtigen (prüft auch die Sprache).
   Wurde an der Webseite (`index.html`, `css/`, `js/`, `bilder/`) etwas geändert: zusätzlich **`handy-anschauer`**
   (Bildschirmfotos iPhone/Android/Laptop, `tests/anschauen.js`).
3. Was auf `main` landet, ist sofort live (Webseite). Auf `main` nur mit Okay der Projektleitung.
4. Änderungen am Programm (`apps-script/Mails.gs`) wirken erst, wenn die Projektleitung es in Apps Script
   erneuert (`anleitungen/programm-einrichten.md`, Teil A). Darum Programmänderungen sammeln.

### Helfer (Subagenten, `.claude/agents/`)
- `kalender-pruefer` – vor jeder Veröffentlichung: Personendaten, Tests, Entscheide, Technik, Sprache.
- `handy-anschauer` – Aussehen auf iPhone, Android, Laptop; Titelbilder mit `--titelbilder`. Ersetzt nicht den Test auf dem echten Handy.
- `anlass-pruefer` – liest nur das Blatt «Kalender» und meldet Lücken (Zeit, Ort, Veranstalter, alte Kategorien, Doppelte, Logo-Schreibweisen).
  Vor dem PC-Termin und nach grösseren Nachträgen. Sein Bericht kommt nie in die Ablage.

### /clear
- Lange Gespräche werden unübersichtlich. Wenn ein Thema abgeschlossen ist (gebaut, geprüft, veröffentlicht oder
  bewusst vertagt), **STAND.md nachführen** («Hier weitermachen …») und dann der Projektleitung vorschlagen:
  «Guter Moment für /clear – alles Wichtige steht in STAND.md.»
- Nicht mitten in einer offenen Frage oder Fehlersuche vorschlagen, und höchstens einmal pro Thema.
- Nach /clear zuerst STAND.md, KONZEPT.md und ENTSCHEIDE.md lesen (siehe «Zuerst lesen»).

## 4. Gelernte Fehler

Siehe docs/technik.md, «Bekannte Stolpersteine».
