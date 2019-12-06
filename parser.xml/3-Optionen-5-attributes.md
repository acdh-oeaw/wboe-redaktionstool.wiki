# parser.xml - 3 - Optionen - 5 - attributes
```
"attributes": [
  {
    "string": {
      "type": "edit"|"variable"|"fixed",
      "value": Object|"string"
      "valueType": "num+",
      "canBeEmpty": {"use": true},
      "possibleValues": [Object|"string", ...],
      "shouldAttribute": {"use": true},
      "removeIfEmpty": {"use": true},
      "prefix": "string",
      "renameTo": "string",
      "remove": {"use": true}
    }
  }
]
```
## type ("fixed")
* "edit" Wert kann bearbeitet werden.
* "variable" unterschiedliche Werte möglich. (Nicht bearbeitbar)
* "fixed" Wert muss stimmen. (Nicht bearbeitbar)

## value (none)
Standart Wert.
```
"value": {
  "fx": "now"|"orthId"|"random"
}
```
* "now" Aktuelles Datum/Uhrzeit Format: "YYYY-MM-DD"
* "orthId" Automatisch generierte Orth Id. Muss einen Untertag `orth` haben.
* "random" Zufällige Zeichenkombination. Default: `fxCharset` = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789" `fxLen` = 7

## valueType (none)
*TBD*

## canBeEmpty (none)
Wert kann leer sein.

## possibleValues (none)
Liste möglicher Werte. Wenn "type" "edit" ist kann aus diesen Werten ausgewählt werden.
```
"possibleValues": [
  {
    "title": "string",
    "hide": true,
    "value": "string"
  },
  ...
]
```
So kann in der Auswahl ein anderer Text für den Wert angezeigt werden.
Wenn `hide = true` darf der Wert vorhanden sein, steht aber nicht zur Auswahl.

## shouldAttribute (none)
Attribut hinzufügen wenn nicht vorhanden.

## removeIfEmpty (none)
Attribut entfernen wenn der Wert leer ist.

## prefix (none)
String der vor den Wert gesetzt werden soll.

## renameTo (none)
Attribut umbennenen.

## remove (none)
Entfernt Attribut.