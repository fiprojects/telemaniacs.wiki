Soubory pro uživatelské rozhraní jsou umístěny ve složce `/web/src/main/webapp`. 

Ve složce `/web/src/main/webapp/app` je podsložka `common` se souborem `common.js`, který obsahuje společný skript pro všechny stránky a `router.js` s **routerem stránek**. Dále jsou zde podsložky, které vždy odpovídají **logickému celku** stránky (Schedule, Channel, Transmission atp.). V těchto podsložkách jsou umístěny kontrolery, komponenty a šablony (views).

## Jmenné konvence
* Kontrolery pojmenováváme jako **název celku + akce + controller** (např. ChannelAddController) a umisťujeme je do souboru **app/název celku/controller.js** (např. app/channel/controller.js).
* Společné komponenty přidáváme do `common.js`. Komponenty specifické pro logický celek můžeme přidat do stejného souboru jako kontroler.
* Šablony přidáváme do složky logického celku a jako příponu zvolíme `.template.html`. Společné šablony přidáváme do složky `common`.

## Přidání nové stránky
1. Vytvoříme odpovídající kontroler (popřípadě komponenty a views).
2. Všechny *.js soubory je nutné přidat také do index.jsp, na konec stránky, pod poznámku `<!-- AngularJS -->`.
3. Upravíme `app/router.js` a přidáme stránku do routeru.