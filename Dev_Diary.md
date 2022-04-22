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