Webpack, durchsucht angegebene Verzeichnis nach Assets wie CSS-, Less-, Sass-, JS-, Image-Dateien, bearbeitet und Verknüpft diese Login und speichert das Ergebnis als Datei-Bündel ab. 

Die erzeugten Dateien können nun vom Benutzer eingelesen werden. Ziel ist es, die Daten möglichst so zu generieren, dass der Benutzer möglichst viel Daten, sowie sie einmal geladen sind, aus dem Cache nutzen kann.

Für den Kernel, wurde das [Node-Module Oxid-Webpack](https://www.npmjs.com/package/sioweb-oxid-webpack) entwickelt, welches sich leicht anpassen lässt.

### Ziel

Es sollen keine Javascript-Bibliotheken wie jQuery im Head des Shops geladen werden müssen. Außerdem, soll Webpack alle Dateien automatisch analysieren, zusammenfügen und auf das nötigste reduzieren. 

Damit werden dem User möglicherweise mehr Daten überspielt, als er tatsächlich bräuchte, allerdings werden diese durch verschiedene Werkzeuge von Webpack so optimiert, dass dies im Zusammenspiel keine Rolle spielen sollte.

### Installation

**Hinweis:** Für dieses Modul wird [Yarn](https://yarnpkg.com/) benötigt. Für NPM sind weitere Konfigurationen nötig!

Damit die Installation funktioniert, müssen die Beispiel-Dateien des Oxid-Wenpack-Modules in den Root von Oxid kopiert werden. Die Dateien können hier heruntergeladen werden: https://github.com/Sioweb/OxidWebpack/tree/master/example

### Webpack konfigurieren

Die Datei [webpack.config.oxid.js](https://github.com/Sioweb/OxidWebpack/blob/master/example/), welche im Root von Oxid liegt, bildet die Schnittstelle zwischen der Konfiguration von Webpack und [Oxid-Webpack](https://www.npmjs.com/package/sioweb-oxid-webpack).

Hier werden Themes registriert und Standardeinstellungen können hier überschrieben werden.

### Wichtig

Der Kernel ist neu und kaum ein Modul oder Theme wird den Workflow nutzen, bitte vorher Prüfen, ob die Module sich ggf. Umschreiben lassen.

Sollten bereits Dateien mit diesen Namen vorhanden sein, müssen diese um die Informationen in dem Paket ergänzt werden.

Sind alle Daten bereit, kann Oxid-Webpack mit `yarn` oder `npm i` installiert werden. Nach der Installation, kann Webpack mit `yarn build` ausgeführt werden. Während an Assets entwickelt wird, kann auch `yarn watch` verwendet werden, damit Webpack die Änderungen sofort übernimmt.