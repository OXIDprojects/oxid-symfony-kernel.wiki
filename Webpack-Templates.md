Webpack erzeugt ein Set von Dateien. Damit diese Dateien gefunden werden, muss das Tempalte `source/Application/views/TEMPLATE_NAME/tpl/layout/base.tpl` bearbeitet werden.

```
[{block name="base_style"}]
    [{*oxstyle include="css/styles.min.css"*}]
    [{assign var="oConfig" value=$oViewConf->getConfig()}]
    [{assign var='webpack' value=$oConfig->getResourcePath('js/scripts.min-styles.html', false)}]
    [{include file=$webpack}]
    [{oxstyle include="css/styles.min.css"}]
[{/block}]
```
```
[{block name="base_js"}]
    [{include file="i18n/js_vars.tpl"}]

    [{oxscript}]
    [{if !$oView->isDemoShop()}]
        [{oxid_include_dynamic file="widget/dynscript.tpl"}]
    [{/if}]
    
    [{assign var="oConfig" value=$oViewConf->getConfig()}]
    [{assign var='webpack' value=$oConfig->getResourcePath('js/scripts.min-scripts.html', false)}]
    [{include file=$webpack}]
[{/block}]
```

**Hinweis:** Hier wurde ebenfalls die Zeile `[{oxid_include_dynamic file="widget/dynscript.tpl"}]` nach oben gezogen. Diese muss weiter unten entfernt werden.