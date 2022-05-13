### Vorangegangene Arbeit:

- Aufsetzen einer Ubuntu VM mit ILIAS Release v6

### 19. April

- Installation des H5P Plugins
- Erstellen H5P Elemente
- Installation von phpmyadmin für die Analyse der internen Datenstrukturen

### 22. April

- Analyse der [H5P xAPI](https://h5p.org/documentation/x-api) Integration
  - Schreiben einer JavaScript Integration nötig die auf Seiten mit H5P Elementen aktiv ist
- Aktivieren des "Learning Progress" in ILIAS inkl. Cronjob
- Aufsetzen von Learning Locker in einer Ubuntu 20.04 LXC Instanz
  - NodeJS funktioniert nicht, fix via symlink von nodejs auf node
  - Weitere Probleme, fix funktioniert nicht -> Wechsel auf 18.04
  - Installation mit 18.04 erfolgreich
- Verbinden des LRS mit ILIAS
- Einrichten des Cronjobs für den www-data user: `php /var/www/html/ilias/cron/cron.php root mqb@dpu5vrz-grn6XAF ilias`

### 30. April

- Analyse des Lp2Lrs Plugins:
  - Lernfortschritts-Daten werden per Event Hook vom Typ "Services/Tracking" abgefangen und in einer SQL-Tabelle abgelegt
  - Daten werden per CronJob an das LRS gesendet
- Analyse des ILIAS-Testmoduls
  - Daten werden beim fortfahren per POST Request an ILIAS gesendet (alternativ auch per AutoSave)
  - Erstellung eines Tst2Lrs Plugins für den EventHook Plugin Slot
    - ILIAS-Testmodul triggert keine EventHooks
      - Umsetzung analog zu Lp2Lrs nicht möglich
- Schlussfolgerungen für Umsetzung des Tst2Lrs-Plugins analog zur H5P xAPI Schnittstelle
  - Selection-Statements nur über Client-Side JavaScript umsetzbar
    - individuelle Implementierung für jeden einzelnen Fragetypen nötig
    - Backend in ILIAS erforderlich
      - (Nutzung des Backends für das H5P Plugin der Internetlehrer GmbH?)
  - Validierung der Antworten erst nach der Abgabe sinnvoll
    - Umsetzung über CronJob der die Ergebnisse abruft

### 3. Mai

- Fokus auf Erfassung der Ergebnisse und Validierung der Korrektheit dieser nach der Abgabe

### 6. Mai

- Meeting mit der Internetlehrer GmbH
  - Vorstellung des neuen Plugins das einen Background Task statt eines CronJobs nutzt
  - Vorschlag der Einfügung eines zusätzlichen Event Hooks für das Abgreifen der Daten

### 13. Mai

- Suchen einer Stelle zum Einfügen des Event Hooks in das Testmodul
  - Hinzufügen an das Ende der Funktion `performTestPassFinishedTasks` in der Klasse `class.ilTestPlayerAbstractGUI`
- Evaluation diverser Möglichkeiten zum Abgreifen der Antwortdaten via Tst2Lrs Plugin
  - Fehler beim Abgreifen der Antwortergebnisse: `Integrity constraint violation: 1048 Column 'active_fi' cannot be null`
    - Evt. zeitverzögerte Auswertung nötig via CronJob oder Background Task