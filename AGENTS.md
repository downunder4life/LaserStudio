# LaserStudio – Veröffentlichung
Repository: https://github.com/downunder4life/LaserStudio, Branch `main`.

Bei einem ausdrücklich beauftragten fertigzustellenden Versionsupdate ist das Hochladen der geprüften Version Teil des Release-Ablaufs.

1. Aktuellen Stand von `main/index.html`, Versionsnummer und Git-Blob-SHA prüfen; keine neueren Änderungen überschreiben.
2. Version konsistent erhöhen. Bestehende Maschinenprotokolle, Stopp-, Referenz- und Freigabeprüfungen unverändert lassen, außer ausdrücklich geprüft und beauftragt. Keine privaten Daten, Zugangsdaten, Controller-Freigaben oder gespeicherten Nutzerprojekte veröffentlichen.
3. HTML/JavaScript validieren, relevante Regressionstests ausführen und echte Hardwaretests klar von Simulationen unterscheiden.
4. Vollständige neue `index.html` (klein!) in der Repo-Wurzel auf `main` committen. Falls externe Icon-Dateien geändert oder neu benötigt werden, diese gemeinsam committen. Keine anderen Dateien löschen, keine Force-Pushes. Die angebundene Schnittstelle nutzen, wenn schreibberechtigt; bei HTTP 403 den angemeldeten GitHub-Browser für den gezielten Upload nutzen.
5. Veröffentlichte Datei abrufen, Git-Blob-SHA und Versionsnummer vergleichen und vorhandenen GitHub-Pages-Deploy-Status prüfen. Bei Fehlern nicht behaupten, dass veröffentlicht wurde.
6. Im Ergebnis Version, Commit und Teststand melden. Keine automatische Hardwareaktion im Release-Ablauf.

GitHub Pages nutzt die bestehende Konfiguration. Der Release-Workflow enthält keine Zugangsdaten und verändert keine Repository-Schutzregeln.
