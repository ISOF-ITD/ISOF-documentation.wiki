Kartsidor använder sidmall som kallas för "Fullbredd kartsida". Den mallen innehåller bara ISOF logga och två menyer.

Kartsidor behöver `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />` som snippet i "Properties" för sidan. Det behövs även lägga till css-filen för kartsidan i "Properties / Local CSS assets".

På sidan läggs till en HTML modul. Content ska vara "Custom HTML code". För sägenkartan gäller den här kod:

```html
<!-- Initialisera Faceboook API och Twitter API för att "dela" knapparna skulle fungera -->
<div id="fb-root"></div>
<script>(function(d, s, id) {
   var js, fjs = d.getElementsByTagName(s)[0];
   if (d.getElementById(id)) return;
   js = d.createElement(s); js.id = id;
   js.src = "//connect.facebook.net/en_US/sdk.js#xfbml=1&version=v2.6";
   fjs.parentNode.insertBefore(js, fjs);
}(document, 'script', 'facebook-jssdk'));</script>

<script>window.twttr = (function(d, s, id) {
    var js, fjs = d.getElementsByTagName(s)[0],
      t = window.twttr || {};
    if (d.getElementById(id)) return t;
    js = d.createElement(s);
    js.id = id;
    js.src = "https://platform.twitter.com/widgets.js";
    fjs.parentNode.insertBefore(js, fjs);

    t._e = [];
    t.ready = function(f) {
      t._e.push(f);
    };

    return t;
  }(document, "script", "twitter-wjs"));
</script>

<!-- Div elementet var React.js applikationen ska visas. -->
<div id="app"></div>

<!-- Inkludera app.js skripten som innehåller koden till själva applikationen. -->
<script src="http://www4.sprakochfolkminnen.se/sagner/js/app.js"></script>
```

Det går att lägga till flera kartsidor som kommer då att visas i en röd meny ner till höger på kartsidornar. Det går även att lägga till undersidor för kartor (t.ex. "Om sägenkartan") som kommer visas på en vit meny överst till höger. Strukturen i Sitevision ska se ut så:

![](https://github.com/ISOF-ITD/ISOF-documentation/raw/master/Sitevision-kartsidor-sitemap.png)