## Die grundsätzliche Verwendung

### Erstellen oder Bearbeiten von Seiten
Melden Sie sich an, klicken Sie auf "Neue Seite erstellen" oder "Bearbeiten", ausfüllen und senden Sie das Formular ab. Zusätzliche Optionen wie der verwendeten Vorlage sind unter "Eigenschaften" festgelegt.

### Hinzufügen einer Seite in das Menü
Gehen Sie auf "Adminisration" und wählen Sie "Menüs". Wählen Sie das Menü, das Sie bearbeiten möchten. Im Bearbeitungsformular können Sie dann das Menü der Seite hinzufügen. Die Kategorien sind für die Hervorhebung aktiver Menüpunkte (wie jetzt "Dokumentation"). Um dies nutzen zu können, müssen auch die Kategorie, in den Seiteneigenschaften festlegen.

### Aktuelles und Übersichtsseiten
Erstellen Sie eine neue Seite, und wählen Sie "News-Seite" oder "Übersichtsseite" als Seitentyp in den Eigenschaften. Um eine Seite in den News oder Übersichtsseite, zu bearbeiten einzufügen oder eine neue Seite zu erzeugen, wechseln Sie zu "Include" und wählen Sie die Seite, auf der sie aufgenommen werden sollten ("In"). Dann geben Sie den Teaser Headline und die teser - dies wird in den Nachrichten oder Übersichtsseite angezeigt. Mit "Bestell-Nr." können Sie die Teaser in Übersichtsseiten einstellen. Die Reihenfolge, in News-Seiten ist chronologisch.

### Einfache Nachrichtenseiten
Auf einfache News-Seiten können Sie nur Nachrichten hinzufügen, ohne das Anlegen neuer Seiten für jedes Element.

### RSS Feeds und XML-Sitemaps
Wie in Übersichtsseiten können Sie die Seiten in RSS-Feeds und XML-Sitemaps enthalten. Erstellen Sie eine neue Seite mit Seitentyp RSS-Feed oder XML-Sitemap, dann sind die Seiten, die Sie in die es mögen (schließen »In: RSS-Feed / XML Sitemap). Der Titel des RSS-Feed wird der Seitentitel, die Beschreibung die Bezeichnung in "Eigenschaften" zu sein.

### Fotogalerien
Zuerst müssen Sie eine Foto-Galerie erstellen (Administration → Fotogalerien → Neuen Galerie. Dort können Sie Bilder hinzufügen und Titel und Beschreibungen. Nachdem Sie eine Foto-Galerie erstellt haben kann man es in eine Fotoseite einfügen (Seitentyp "Fotoseite" mit dem Name der Galerie als Seitentyp-Parameter) oder die Galerie mit der Galerie-Tag einfügen `[gallery:NAME_OF_THE_GALLERY]`

### Anpassung des Layouts
phpSQLiteCMS nutzt PHP-Vorlagen, um die Seiten (vorzugsweise mit Anzeigen alternative Syntax). Die Vorlagen werden im Unterverzeichnis Templates gespeichert. Sie können die Vorlage in den Seiteneigenschaften festlegen, beim Bearbeiten oder Erstellen einer Seite. Die Standardvorlage ist default.tpl.

### Globale Inhaltsblöcke
Sie können globale Inhaltsblöcke (Administration → Globale Inhaltsblöcke) definieren und diese auf mehreren Seiten oder in einer Vorlage. Das folgende Template-Code umfasst die Global Content Block # 1 in den Seiteneigenschaften festgelegt: 
`<?php if($gcb_1 && isset($gcb[$gcb_1])) echo $gcb[$gcb_1]; ?>` 
Dies zeigt die globale Inhaltsblock mit der ID 1 auf allen Seiten unter Verwendung der Schablone: 
`<?php echo $gcb[1]; ?>`

### Datensynchronisation
Da SQLite ist dateibasierte Datensynchronisation ist einfach: Wenn Sie Seiten auf Ihrem lokalen Server bearbeiten können Sie die Daten nach dem Hochladen der Datei /cms/data/content.sqlite synchronisieren. Aber nicht laden /cms/data/entries.sqlite da dies alle Kommentare löschen! Sie können beide Dateien für die Sicherung Zwecke herunterladen.

### Spam-Schutz
Sie können festlegen, nicht akzeptiert Worten, IP-Adressen und User-Agents und Sie können verwenden Akismet als Spam-Schutz (Administration → Spamschutz).
