Webpack, durchsucht angegebene Verzeichnis nach Assets wie CSS-, Less-, Sass-, JS-, Image-Dateien, bearbeitet und Verknüpft diese Login und speichert das Ergebnis als Datei-Bündel ab. 

Die erzeugten Dateien können nun vom Benutzer eingelesen werden. Ziel ist es, die Daten möglichst so zu generieren, dass der Benutzer möglichst viel Daten, sowie sie einmal geladen sind, aus dem Cache nutzen kann.

Für den Kernel, wurde das [Node-Module Oxid-Webpack](https://www.npmjs.com/package/sioweb-oxid-webpack) entwickelt, welches sich leicht anpassen lässt.

### Installation

**Hinweis:** Für dieses Modul wird [Yarn](https://yarnpkg.com/) benötigt. Für NPM sind weitere Konfigurationen nötig!

Damit die Installation funktioniert, müssen die Beispiel-Dateien des Oxid-Wenpack-Modules in den Root von Oxid kopiert werden. Die Dateien können hier heruntergeladen werden: https://github.com/Sioweb/OxidWebpack/tree/master/example

### Wichtig

Der Kernel ist neu und kaum ein Modul oder Theme wird den Workflow nutzen, bitte vorher Prüfen, ob die Module sich ggf. Umschreiben lassen.

Sollten bereits Dateien mit diesen Namen vorhanden sein, müssen diese um die Informationen in dem Paket ergänzt werden.

Sind alle Daten bereit, kann Oxid-Webpack mit `yarn` oder `npm i` installiert werden. Nach der Installation, kann Webpack mit `yarn build` ausgeführt werden. Während an Assets entwickelt wird, kann auch `yarn watch` verwendet werden, damit Webpack die Änderungen sofort übernimmt.