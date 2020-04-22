Der Kernel erlaubt Routen von Symfony zu verwenden. Dazu klinkt sich das Modul in die Klasse ShopControl von Oxid ein und prüft zunächst, ob die Route in der URL als konfigurierte Route existiert. Existiert die Route nicht, wird der ganz normale Oxid-Standard verwendet.

In diesem Beispiel wird ein fiktives Module `ArticleRating` (oxid-comunity/articlerating) aufgebaut.

Damit Routen geladen werden können, muss das Modul wie folgt aufgebaut sein:

```
- src/
    - Controller/
        - ArticleRatingsController.php (name must end with *Controller.php)
        - ArticleXyzController.php (just as example)
    - Extension/
        - Extension.php
    - Resources/
        - config/
            - routing.yml
    - OxidCommunityArticleRatingsBundle.php    
- composer.json
```

#### Extension.php

Die Extension kann verwendet werden, um weitere Konfigurationen in der Methode `load` zu laden, in diesem Fall benötigen wir die Klasse allerdings nur, um den Alias zurückzugeben.

```
<?php

declare (strict_types = 1);

namespace Ci\Oxid\Hotspots\Extension;

use Symfony\Component\DependencyInjection\ContainerBuilder AS BaseContainerBuilder;
use Symfony\Component\DependencyInjection\Extension\Extension AS BaseExtension;

class Extension extends BaseExtension
{
	/**
	 * {@inheritdoc}
	 */
	public function getAlias()
	{
		return 'oxid-comunity-articlerating';
    }

  
    public function load(array $configs, BaseContainerBuilder $container){}
}
```

#### routing.yml

In der `routing.yml`, voraussichtlich ab Oxid 6.3 `routing.yaml`, werden zwei Routen definiert. Wichtig ist die Reihenfolge, der Kernel liefert das erste passende Resultat zurück. Als letzte Route empfiehlt es sich eine `CatchAll` Route zu definieren, die alle Routen nach dem Basismuster `/oxidcommunity/articleratings/` abfängt um ggf. Fehler zu entdecken.

```
oxid_community_api_article_ratings:
    path: /oxidcommunity/articleratings/{id}/
    methods: [GET]
    defaults:
        _controller: "OxidCommunityArticleRatingsBundle:ArticleRatings:detail"
    requirements:
        id: .+

ci_oxid_api_hotspots:
    path: /oxidcommunity/articleratings/
    methods: [GET]
    defaults:
        _controller: "OxidCommunityArticleRatingsBundle:ArticleRatings:index"
```