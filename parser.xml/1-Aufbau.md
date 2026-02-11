# parser.xml - 1 - Aufbau

```
<?xml version="1.0" encoding="UTF-8"?>
<objParser type="lioe" version="0.9.1" subversions="Vollartikel,Grundlagenartikeln">
  <xmlParserHeader>
    ...
  </xmlParserHeader>
  <objParserContent>
    ...
  </objParserContent>
  <objParserSystem>
    <options>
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

## objParser
Rahmen für die zu verarbeitende Vorlage.
`type` enthält die Bezeichnung,\n
`version` die Version des Parsers und\n
`subversion` die verfügbaren Subversionen für Importweichen.

## xmlParserHeader
Oben einzufügende Daten. Für `<` `&lt;` und für `>` `&gt;` verwenden.

## objParserContent
Hauptbereich der zu erzeugenden XML Datei.

## objParserSystem
Für Optionen und Vorlagen die im Hauptbereich verwendet werden.

### options
Vorlagen für Optionen. Enthält:
```
<?optionsPreset { "id": "nameSimple", options }?>
```

### tags
Vorlagen für Tags.

## objParserPreview
Hauptbereich für die zu erzeugende Vorschau.