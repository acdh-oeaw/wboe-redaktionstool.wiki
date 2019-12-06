# parser.xml - 3 - Optionen - 3 - tag
```
"tag": [
  "multiple",
  "possibleTag",
  "anywhere",
  "shouldTag",
]
```
## mulitple (null)
Tag darf öfter als ein mal vorkommen.

## possibleTag (null)
Tag muss nicht unbedingt vorhanden sein.

## anywhere (null)
Tag darf an belieber Stelle innerhalb der Geschwister vorkommen.

## shouldTag (null)
Wenn der Tag nicht vorhanden ist wird er hinzugefügt.

-----

#### Beispiel:
```
"tag": { "possibleTag": {"use": true}, "shouldTag": null, "anywhere": {"use": false} }
```