# parser.xml - 3 - Optionen - 2 - Basis
```
"id": none|"id",
"title": none|"titel",
"tagAsTitle": true|false,
"tag": [ ... ],
"oldTags": [ ... ],
"value": [ ... ],
"attributes": [ ... ],
"tagHasChildWithAttribute": { ... },
"editor": { ... },
"layout": { ... },
"previewLayout": { ... },
"xml": [ ... ]
```

## id (none)
Individuelle, Parser Interne, ID für z.B. `<?copy { "fromId": "id" } ?>`. Optional.

## title (none)
Titel der angezeigt werden soll. Optional.

## tagAsTitle (true)
Wenn der Tag als Titel verwendet werden soll. Optional.

## tag (none)
Erweiterte Optionen für den Tag.

## oldTags (none)
Liste mit Strings der alten Namen des Tags.

## value (none)
Erweiterte Optionen für den Inhalt des Tags.

## attributes (none)
Erweiterte Optionen für die Attribute des Tags.

## tagHasChildWithAttribute (none)
*TBD* - Beschreibung folgt ...

## editor (none)
Erweiterte Optionen für den Editor.

## layout (none)
Erweiterte Optionen für das Layout.

## previewLayout (none)
Erweiterte Optionen, die die `layout`-Optionen, für die Vorschau überschreibt.

## xml (none)
Erweiterte Optionen für XML.


-----

#### Beispiel:
```
<entry>
  <?options {
    "title": "Eintrag",
    "layout": {
      "hideTitle": true
    },
    "attributes": [{"n": {"type": "edit", "valueType": "num+", "canBeEmpty": {"use": true}}}]
  } ?>
</entry>
```