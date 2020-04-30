Der Kernel erweitert Oxid um die Funktionen von Symfony und bringt weitere Funktionen bei der Installation von Modulen mit sich. Nach der Installation, bleiben sämtliche Funktionen und Workflows von Oxid erhalten, die Symfony Workflows werden lediglich hinzugefügt.

### Hinweis Oxid 6.2

Der Kernel kann nicht für Oxid 6.2 genutzt werden, da die Symfony-Versionen sich gegenseitig ausschließen. Voraussichtlich, kann der Kernel ab 6.3 problemfrei eingesetzt werden.

### Wer benötigt den Kernel?

Die Zielgruppe sind in erster Linie Entwickler. Sie entwickeln ein Modul und binden den Kernel als Abhängigkeit, in ihre Module ein. Bei der Installation, werden diese Module dann entsprechend behandelt. 

### Mögliche Probleme / Troublesooting

*Falsch benannte Klassennamen.* Es kann durchaus passieren, dass Module die Klasse `ShopControl` klein schreiben, oder gänzlich unterschiedlich benannt haben. Auch diese Klassen müssen in der Ladereihenfolge vor dem Kernel positioniert werden.

*Nach installation eines Modules läuft Oxid Kernel nicht mehr.* Denn dass neue Modul nutzt vermutlich auch die Klasse `ShopControl` und die Ladereihenfolge muss angepasst werden.

**Hinweis:** Eine automatische Ladereihenfolge steht auf der Todo-Liste.

### Beispiel

Das Modul [sioweb/oxid-api](https://github.com/Sioweb/OxidApi) basiert auf diesem OxidKernel und fügt eine REST-API hinzu, mit der Daten aus Oxid abgegriffen werden können. OxidKernel wird automatisch installiert, wenn `composer req sioweb/oxid-api` ausgeführt wird.

### Konfiguration

Die Config wird weitgehends automatisch eingerichtet. Nach der Installation wird im Root des Shops das Verzeichnis `/kernel/` angelegt. Hier können dann die Symfony-Typischen Configs etc. verwendet werden.

#### parameters.yml & Datenbank?!

Die Datei parameters.yml wird automatisch unter `/kernel/config/parameters.yml` eingerichtet. Sämtliche Einstellungen aus `/source/config.inc.php` werden in lowercase dorthin übernommen und gespeichert.

Datenbank-Parameter werden automatisch in Symfony-Konforme Namen umgewandelt.

#### Eigene Configs?

Unter `/kernel/config/` kann die Datei `config_prod.yml` angelegt werden. OxidKernel lädt diese dann nach. Später wird vermutlich auch eine `config_dev.yml` möglich sein. Bis auf weiteres, gibt es allerdings nur die 'prod'-Environment.