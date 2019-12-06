# parser.xml - 3 - Optionen - 4 - value
```
"value": [
  "edit",
  "required",
  { "is": { ... } },
  { "autoCreateValue": none|"string" },
]
```
## edit (none)
Wert kann bearbeitet werden.

## required (none)
Wert muss angegeben sein.

## is (none)

```
"is": {
  "value": none|"string",
  "use": true|false,
  "possibleValues": [ Object|"string", ... ]
  "shouldValue": none|"string",
}
```
### value (string)
Standard Wert.

### use (true)
`is` wird benutzt.

### possibleValues (none)
Liste mit Strings von möglichen Werten.
```
"possibleValues": [
  {
    "value": "string", "hide": true, "attribute": {"attribut": "string"}
  },
  ...
]
```
Setzt Wert und Attribut.
Wenn `hide = true` darf der Wert vorhanden sein, steht aber nicht zur Auswahl.

### shouldValue (none)
Wenn der aktuelle Wert abweicht wird er mit diesem überschrieben.

## autoCreateValue (none)
Wenn der Tag automatisch erstellt wurde wird dieser Wert eingetragen. (Kann, wenn `edit`, bearbeitet werden.)

-----

#### Beispiel:
```
"value": ["edit", "required", {"is": {"value": "Femininum", "possibleValues": ["Maskulinum", "Femininum", "Neutrum"]}}]
```