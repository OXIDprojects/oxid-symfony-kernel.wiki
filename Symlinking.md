Damit Dateien nicht unnötig doppelt in Oxid gespeichert werden, können Entwickler ihr Modul so erstellen, dass alle Dateien unter `/source/modules/**` und `/Application/view/**` als Symlink angelegt werden. 

Es gibt zwei unterschiedliche Packet-Typen für Symlinks: `oxidkernel-module` und `oxidkernel-theme`.

### oxidkernel-module

Das Modul muss nach folgendem Muster aufgebaut sein:

```
- src/
    - Controller/
    - Models/
    - Resources/
        - config/
            - services.yaml
            - listener.yaml
            - routes.yaml
        - oxid/
            - Smarty/
            - views/
            - menu.xml
            - metadata.php
        - public/
            - js/
                script.js
            - less/
                style.less
            - scss/
                style.scss
- composer.json
``` 