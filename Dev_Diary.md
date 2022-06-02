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

### 15. Mai

- Fehler beim Abgreifen der Antwortergebnisse wurde durch fehlerhafte Parameterübergabe herbeigeführt
- Erste Möglichkeit zum Abrufen der Testdaten gefunden:
  - Erstellung eines `ilObjTest` und Abrufen der Testergebnisse via `->getTestResult`
  - Genaue Ergebnisse und Antworten über `ilObjTestGUI` und dann `->object->createQuestionGUI` und `->getSolutionOutput($active_id, $pass, ...)`
    - Nachteile: 
      - HTML Parsing erforderlich (Overhead)
      - Question Type spezifisch
      - Zwei Aufrufe nötig, `$show_correct_solution` mit false/true für Nutzerantwort/korrekte Lösung
    - Vorteile:
      - Komplette Auswertung analog zu H5P answered statement möglich
  - Alternative Auswertungsmöglichkeit über den Direktzugriff auf die Rohdaten
    - Nachteile:
      - Größerer Arbeitsaufwand, da nicht direkt ersichtlich wie sich die Nutzerantwort/korrekte Lösung auslesen lässt
      - Codeduplizierung, da bestehender Anzeigecode von ILIAS nicht zum Einsatz kommen kann
    - Vorteile
      - Kein HTML Parsing nötig (Efficency)
- Offene Fragen für das nächste Meeting (17. Mai)
  - Festlegung auf ein MVP
    - Welche Daten **müssen** in das LRS via xAPI übertragen werden?
      - einfach ermittelbar
        - erreichte Punktzahl, Maximalpunktzahl (pro Frage/gesamt)
        - bestanden? (gesamt)
      - mittlere Komplexität
        - Name des Tests (gesamt)
        - Fragestellung (pro Frage)
        - Name der Frage (pro Frage)
        - Beschreibung der Frage (pro Frage)
      - hohe Komplexität (Umsetzung Fragetypspezifisch)
        - alle Antwortmöglichkeiten mit Beschreibung (pro Frage)
        - korrekte Antwortmöglichkeit(en) (pro Frage)
        - ausgewählte Antwortmöglichkeit des Prüflings (pro Frage)
    - Welche Fragetypen sollen unterstützt werden? (nur für Daten mit hoher Komplexität erforderlich)

### 19. Mai

- Generierung von xAPI Statements für den Testabschluss
  - Beispiel Statement: ```{"timestamp":"2022-05-19T18:12:10.000000+02:00","actor":{"objectType":"Agent","mbox":"mailto:[6@f269323f-fa99-4102-81fa-2e6ee79d13e8.ilias](mailto:6@f269323f-fa99-4102-81fa-2e6ee79d13e8.ilias)","name":"root user"},"verb":{"id":"http:\/\/[adlnet.gov](http://adlnet.gov/)\/expapi\/verbs\/completed","display":{"en-US":"completed"}},"result":{"score":{"scaled":0.5,"raw":1,"min":0,"max":2},"completion":true,"success":true},"object":{"id":"http:\/\/ilias.local\/f269323f-fa99-4102-81fa-2e6ee79d13e8\/486","definition":{"name":{"en-US":"CPU Architectures"},"type":"http:\/\/[adlnet.gov](http://adlnet.gov/)\/expapi\/activities\/module","description":{"en-US":"Test regarding the latest cpu architectures"}}},"context":{"contextActivities":[]}}```

### 21. Mai

- Fehler beim Einfügen der generierten xAPI Statements für den Testabschluss in den Locker LRS
  - context darf nicht leer sein
    - context variable auskommentiert
      - Success
- Abrufen der Nutzerauswhl für `assSingleChoice` und `assNumeric`
  - Später auslesen der sonstigen Parameter, analog zu H5P

### 24. Mai

- Fix für die Context Details des Tests
  - Abruf der Testergebnisse via `ref_id` statt `obj_id`
- Cleanup der `ilTst2LrsXapiStatement` Klasse
  - Entfernen von redundantem Code
- Hinzufügen von xAPI Statements für die einzelnen Antworten
  - Klasse `ilTst2LrsXapiTestResponseStatement`
  - Rückgabe des Ergebnisses `score`
    - `completion` wenn Test final abgeschlossen
    - `success` wenn der gesamte Test bestanden ist
  - Rückgabe von `context`
    - Parent (Testobjekt)
  - Rückgabe von `object`
    - `id` besteht aus Test-ID + `/` + Question-ID
    - weiterhin Rückgabe des Namens der Frage

### 2. Juni

- Ergänzung der Klasse `ilTst2LrsXapiTestResponseStatement`

  - Modifikation der `score`
    - Rückgabe von `completion` = `true`, wenn die Frage auch beantwortet wurde (analog zu H5P)
  - Ergänzung der `choices`
    - Anzeige der möglichen Choices
    - Anzeige der korrekten Auswahlmöglichkeiten

  
