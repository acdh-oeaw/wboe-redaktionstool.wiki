# parser.xml - 3 - Optionen - 6 - editor

```
"editor": {
  "addTitle": none|"string",
  "noAddButton": false|true,
  "addButtonSort": none|"number",
  "onlyLastElementHasAddButton": false|true,
  "parentInContext": false|true,
  "draggAble": false|true,
  "fxFunction": {
    "name": "XRlvModal"|"GeoSelect",
    ...
  }
}
```

## addTitle (none)
Titel des Hinzufügen-Knopfs.

## noAddButton (none)
Der Hinzufügen-Knopf wird nicht angezeigt.

## addButtonSort (none)
Um die Hinzufügen-Knöpfe zu sortieren.

## onlyLastElementHasAddButton (none)
Der Hinzufügen-Knopf wird nur beim letzten Element angezeigt.

## parentInContext (none)
Im Kontextmenü des Elements werden auch die Kontextinformationen des übergeordneten Elements angezeigt.

## draggAble (none)
Elemente können per Drag'n'Drop verschoben werden.

## fxFunction (none)
### XRlvModal
Zum verlinken auf Inhalte anderer Artikel.
### GeoSelect
Zur Auswahl des Ortes.
```
"fxFunction": {
  "name": "GeoSelect",
  "filename": "Ortsdatenbank_Orte-Gemeinden-Kleinregionen-Großregionen-Bundesländer_nur+Ö+STir.xlsx",
  "fields": [
    { "name": "Gemeinde", "possible": true },
    { "name": "Kleinregion", "possible": true },
    { "name": "Großregion", "possible": true },
    { "name": "Bundesland", "possible": true }
  ],
  "autoUse": "justFirst"
}
```