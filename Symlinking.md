Damit Dateien nicht unnötig doppelt in Oxid gespeichert werden, können Entwickler ihr Modul so erstellen, dass alle Dateien unter `/source/modules/**` und `/Application/view/**` als Symlink angelegt werden. 

Es gibt zwei unterschiedliche Packet-Typen für Symlinks: `oxidkernel-module` und `oxidkernel-theme`.

### oxidkernel-module

Das Modul muss nach folgendem Muster aufgebaut sein:

```
- src/
    - Controller/ (optional)
    - Models/ (optional)
    - Resources/
        - config/ (optional)
            - services.yaml
            - listener.yaml
            - routes.yaml
        - oxid/ (required)
            - Smarty/
            - views/
            - menu.xml
            - metadata.php (required)
        - public/ (optional; required for symlink to /out/assets/module)
            - js/
                script.js
            - less/
                style.less
            - scss/
                style.scss
- composer.json (required)
```

Die Dateien unter `/src/Resources/oxid/`, werden bei der Installation nach `/source/modules/*` verlinkt. Der genauen Pfad nach `/source/modules/*`, wird in der `composer.json` hinterlegt.

Dateien unter `/src/Resources/public/`, werden bei der Installation nach `/source/out/assets/modules/packagename/` verlinkt. Der Entwickler hat nun die Wahl, die Scripts per Webpack/Grunt/Gulp automatisch aus diesen Verzeichnissen zu laden, oder den Pfad per `oxscript` anzugeben.

**Hinweis:** Es besteht keine Pflicht, das `/public` Verzeichnis zu wählen. Wer es gerne möchte, kann seine Assets weiterhin unter `/oxid` speichern.

### oxidkernel-theme

Themes werden so ähnlich aufgebaut, wie `oxidkernel-modules`, allerdings werden hier keine Klassen benötigt:

```
- src/
    - Resources/
        - oxid/
            - build/
            - de/
            - img/
            - out/
            - tpl/
            - offline.html
            - setup.sql
            - theme.php
        - public/ (optional)
            - css/
            - entry/ (required if using webpack)
            - fonts/
            - img/
            - js/
            - less/
                - _start.less (required if using less and webpack)
            - scss/
                - _start.scss (required if using scss and webpack)
            - 
- composer.json
```

