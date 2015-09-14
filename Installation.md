## Installation

1. Laden Sie die Scriptdateien auf Ihren Server
2. Abhängig von Ihrer Serverkonfiguration müssen Sie die Schreibrechte der folgenden Dateien / Verzeichnisse ändern:
* **cms/data** - Verzeichnis der SQLite-Datenbank-Dateien, muss Schreibrechte für den Webserver haben
* **content.sqlite, entries.sqlite** und **userdata.sqlite** - SQLite-Datenbank-Dateien, müssen beschreibbar vom Webserver sein
* **cms/cache** - Cache-Verzeichnis muss beschreibbar sein, wenn die Caching-Funktion verwendet werden soll
* **cms/media** und **cms/files** - müssen beschreibbar sein, wenn Sie, den Datei-Uploader verwenden möchten
3. Ready! Sie sollten nun in der Lage sein, die Index-Seite, indem Sie die Adresse, auf die Sie phpSQLiteCMS (zB http://example.org/path/to/phpsqlitecms/) hochgeladen haben zugreifen zu können. Um die Seite zu verwalten, gehen Sie zu http://example.org/path/to/phpsqlitecms/cms/. Das Standard-Admin userdata ist: Benutzername: admin, Passwort: admin. Bitte sofort ändern!