# parser.xml - 2 - Basis Befehle

## `<?text { "options": { optionen } } ?>`
Reiner Text.

## `<?options { optionen } ?>`
Setzt die Einstellungen des übergeordneten Tags.

## `<?optionsPreset { "id": "id", optionen } ?>`
Setzt die Einstellungen als Preset.\
`id` muss gesetzt sein!

## `<?import "datei" ?>`
Datei an dieser Stelle importieren.\
`datei` muss eine XML-Datei sein!

## <?import subversion="subversion" "datei" ?>
Datei an dieser Stelle importieren wenn die aktuelle Subversion ausgewählt ist.\
`datei` muss eine XML-Datei sein!

## `<?copy { "fromId": "id", "options": { optionen } } ?>`
Tag an diese Stelle kopieren.\
`id` eines vorhandenen Tags.\
`optionen` überschreiben vorhandenen `options` des Tags und sind optional.

## `<?copyOptions { "fromId": "nameSimple", "options": { optionen } } ?>`
Setzt die Einsetllungen des übergeordneten Tags entsprechend dem Preset.\
`optionen` überschreiben vorhandenen `options` des Presets und sind optional.
