# parser.xml - 3 - Optionen - 7 - layout

```
"layout": [ "hidden" ]

"layout": {
  "frame": "panel"|"panelClosed"|"box"|"line"|"inline"|"justChilds"|"hide",
  "hideTitle": none|true,
  "header": none|"string",
  "headerSize": none|number,
  "headerTop": none|"string",
  "headerTopSize": none|number,
  "before": none|"string",
  "after": none|"string",
  "beforeIf": { ... },
  "afterIf": { ... },
  "beforeIfNotFirst": none|"string",
  "newlineIfNotFirst": none|true,
  "bold": none|true,
  "italic": none|true,
  "fontsize": none|number,
  "ls1pt": none|true,
  "spaceBefore": none|number,
  "spaceAfter": none|number,
  "spaceTopBefore": none|number,
  "showAttributeBefore" : { ... },
  "showAttributeAfter" : { ... },
  "hideWithoutContent": none|true,
  "noSpaceAfter": none|true,
  "autospace": none|true,
  "prevAutospace": none|true,
  "noSpaceAfterHyphen": none|true,
  "fxPreview": none|true,
  "multiple": {
    "join": none|"string",
    "header": none|"string",
    "headersize": none|number,
    "before": none|"string",
    "after": none|"string",
    "beforeIf": { ... },
    "afterIf": { ... },
    "spaceBefore": none|number,
    "spaceAfter": none|number,
    "enumerateFX": none|true|"gt1",
  }
}
```

## hidden (none)
Tag nicht anzeigen.

## frame ("panel")
* "panel" Tag als Panel zum öffnen/schließen anzeigen.
* "panelClosed" - Tag im geschlossenen Panel anzeigen.
* "box" Tag als Box anzeigen.
* "line" Tag als Zeile anzeigen.
* "inline" Tag als Fließtext anzeigen.
* "justChilds" Tag zeigt nur Kinder an.
* "hide" Tag nicht anzeigen.

## hideTitle (none)
Titel des Tags ausblenden.

## header (none)
Überschrift über Element anzeigen.

## headerSize (none)
Größe der Überschrift. (1 bis 6)

## headerTop (none)
Überschrift über Element anzeigen die auch bei `hideWithoutContent` angezeigt wird.

## headerTopSize (none)
Größe der Überschrift. (1 bis 6)

## before/after (none)
Text vor/nach Taginhalt anzeigen

## beforeIf (none)
Text vor Taginhalt anzeigen wenn vorheriger Tag bestimmte ID hat.
```
"beforeIf": {
  "id": "string",
  "value": none|"string"
}
```
## afterIf (none)
Text nach Taginhalt anzeigen wenn folgender Tag bestimmte ID hat.
```
"afterIf": {
  "id": "string",
  "value": none|"string"
}
```

## beforeIfNotFirst (none)
Text vor Taginhalt anzeigen wenn nicht Erster.

## newlineIfNotFirst (none)
Neue Zeile vor Tag wenn nicht Erster.

## bold (none)
Text fett darstellen.

## italic (none)
Text kursiv darstellen.

## fontsize (none)
Individuelle Fontgröße in Pixel.

## ls1pt (none)
Zeichenabstand 1pt.

## spaceBefore/spaceAfter (none)
Abstand vor/nach dem Tag in Pixel.

## spaceTopBefore (none)
Abstand über Element in Pixel die auch bei `hideWithoutContent` angezeigt wird.

## showAttributeBefore/showAttributeAfter (none)
Attribut anzeigen.
```
"showAttributeBefore" : {
  "attribut": {
    "title": none|"string",
    "hideTitle": none|true,
    "class": none|"text"|"box"|"div"|"right",
    "fx": none|"valWoHt"
  }
}
```
"attribut" - Name des Attributs.
### title (none)
Alternativer Titel für Attribut.
### hideTitle (none)
Titel ausblenden.
### class (none)
* none - Attribut als Attribut-Blase darstellen.
* "text" - Attribut als einfachen Text anzeigen.
* "box" - Attribut in einfacher Box anzeigen.
* "div" - Attribut in einfacher Box über ganze Zeile anzeigen.
* "right" - Attribut als einfachen Text rechtsbündig anzeigen. (Für Vorschau)
### fx(none)
* valWoHt - Immer Attribut Value ohne Hashtag anzeigen. (Für Vorschau)

## hideWithoutContent (none)
Funktioniert nur bei `previewLayout`.\
Inhalt samt `header` usw. ausblenden wenn kein Inhalt vorhanden ist.

## noSpaceAfter (none)
Funktioniert nur bei `previewLayout`.\
Leerzeichen nach Tag weglassen.

## autospace (none)
Funktioniert nur bei `previewLayout`.\
Leerzeichen nach Tag weglassen wenn als nächstes Zeichen ein Punkt, Komma, Semikolon oder Doppelpunkt folgt.

## prevAutospace (none)
Funktioniert nur bei `previewLayout`.\
Leerzeichen vor Tag weglassen wenn vorher ein Bindestrich oder eine Klammer auf kommt.

## noSpaceAfterHyphen (none)
Funktioniert nur bei `previewLayout`.\
Leerzeichen nach Tag weglassen wenn der Text des Tags mit einem Bindestrich endet.

## fxPreview (none)
Blendet Formatierungen bei fxFunktionen aus die ein Preview zum rendern verwenden. (z.B. doppeltes `before`)

## multiple (none)
```
"multiple": {
    "join": none|"string",
    "lastjoin": none|"string",
    "header": none|"string",
    "headersize": none|number,
    "enumerateFX": none|true|"gt1",
  }
```
### join (none)
Zeichenfolge zwischen Elementen anzeigen.\
z.B.: ", " -> "a, b, c, d"

### lastjoin (none)
Zeichenfolge zwischen den letzten beiden Elementen anzeigen.\
Setzt `join` voraus!\
z.B.: " und " -> "a, b, c und d"

### header (none)
Überschrift über Elemente anzeigen.

### headersize (none)
Größe der Überschrift. (1 bis 6)

### enumerateFX (none)
Elemente werden Nummeriert.\
Wenn "gt1" angegeben ist wird nur bei mehr als einem Element die Nummerierung angezeigt.
