# parser.xml - 3 - Optionen - 1 - Allgemein

```
<?xml version="1.0" encoding="UTF-8"?>
<objParser>
  <xmlParserHeader>
    &lt;?xml version="1.0" encoding="UTF-8"?&gt;
    ...
  </xmlParserHeader>
  <objParserContent>
    ...
  </objParserContent>
  <objParserSystem>
    <options>
      <?optionsPreset { ... } ?>
      ...
    </options>
    <tags>
      ...
    </tags>
  </objParserSystem>
  <objParserPreview>
    ...
  </objParserPreview>
</objParser>
```

## `<objParser>`
Enthält die zu verarbeitenden Anweisungen.

## `<xmlParserHeader>`
Enthält den HTML kodierten Kopf für die zu erzeugende XML-Datei

## `<objParserContent>`
Der Inhalt für den Editor und die XML-Datei

## `<objParserSystem>`
Weiter Optionen für die Verarbeitung.

## `<options>`
Hier können Vorlagen für Optionen angegeben werden. Siehe `optionsPreset`

## `<tags>`
Hier können Vorlagen für Tags angegeben werden.

## `<objParserPreview>`
Hier wird der Rahmen für die Vorschau definiert.