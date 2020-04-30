Der Kernel erweitert Oxid um die Funktionen von Symfony und bringt weitere Funktionen bei der Installation von Modulen mit sich. Nach der Installation, bleiben sämtliche Funktionen und Workflows von Oxid erhalten, die Symfony Workflows werden lediglich hinzugefügt.

### Wer benötigt den Kernel?

Die Zielgruppe sind in erster Linie Entwickler. Sie entwickeln ein Modul und binden den Kernel als Abhängigkeit, in ihre Module ein. Bei der Installation, werden diese Module dann entsprechend behandelt. 

### Mögliche Probleme / Troublesooting

*Falsch benannte Klassennamen.* Es kann durchaus passieren, dass Module die Klasse `ShopControl` klein schreiben, oder gänzlich unterschiedlich benannt haben. Auch diese Klassen müssen in der Ladereihenfolge vor dem Kernel positioniert werden.

*Nach installation eines Modules läuft Oxid Kernel nicht mehr.* Denn dass neue Modul nutzt vermutlich auch die Klasse `ShopControl` und die Ladereihenfolge muss angepasst werden.

**Hinweis:** Eine automatische Ladereihenfolge steht auf der Todo-Liste.