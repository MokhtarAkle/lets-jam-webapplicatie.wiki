Nadat ik feedback had ontvangen tijdens een van mijn asessements dat ik me meer moest betrekken bij front-end, heb ik me opgeschreven bij verschillende front-end gerelateerde nieuwsbrieven. Dit heb ik gedaan omdat het in mijn hoofd de makkelijkste manier is om veel verschillende informatie rondom ontwikkelingen binnen te krijgen zonder hier zelf achter aan te hoeven gaan. Tijdens het maken van mijn component voor sprint 18 heb ik veel informatie uit deze nieuwsbrieven gebruikt voor mijn component.

## CSS-weekly
### Issue 571
In issue 571 (https://css-weekly.com/issue-571/) was er een artikel over web performance dat over veel best-practices en alternatieve tools ging. Veel van de informatie in het artikel hadden we al extensief behandeld en toegepast in eerdere projecten maar de alternatieve tools die aangeboden werden waren wel nieuws. 

Artikel link: https://www.htmhell.dev/adventcalendar/2023/14/?utm_source=CSS-Weekly&utm_campaign=Issue-571&utm_medium=web#look

Het artikel behandeld de verschillende concepten waarop worden getest om de performance van een website te bepalen, verschillende tools om mee te testen en tips om performance te verbeteren. Het meest interessante was de tool webpagetest waarmee je de performance test enorm kan personaliseren.

## https://www.webpagetest.org/

![image](https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/45001009/fb3eba81-70ec-4f3d-86fa-fa5e9492bd47)

Op deze site kan je dingen zoals test-locatie, browser, verbinding type, viewport etc. personaliseren om tests te doen die jouw doelgroep goed omvatten. De resultaten zijn redelijk extensief met de optie om meer informatie te krijgen na betaling maar de gratis aangeboden informatie is ook erg handig en vaak meer extensief dan lighthouse.  

![image](https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/45001009/940bf27b-215f-4953-8ce6-e3907464394d)

### Issue 574 

In issue 574 (https://css-weekly.com/issue-574/) kwam een artikel voor over 5 CSS snippets die elke developer hoort te weten in 2024. Dit leek me wel interessant dus heb ik het artikel gelezen en ben ik wat tegen gekomen dat ik kon gebruiken voor mijn component. 

Artikel link: https://web.dev/articles/5-css-snippets-every-front-end-developer-should-know-in-2024?utm_source=CSS-Weekly&utm_campaign=Issue-574&utm_medium=web#let_the_browser_balance_headlines

In dit artikel hebben ze het o.a over de ``text-wrap`` property, een property waar ik al bekend mee was maar niet met de opties ``balance`` en ``pretty``. Blijkbaar kan je de browser de line-break laten balanceren gebaseerd op het aantal karakters of mooier kan maken ten koste van performance met de ``pretty`` optie. 

Mijn reactie component laat een gebruiker een reactie schrijven met geen limiet op karakters of lijnen waardoor je grote onleesbare lappen tekst kan krijgen. Door `` text-wrap: balance `` toe te passen heb ik dit probleem opgelost door tekst automatisch te laten breaken via de browser.

https://github.com/MokhtarAkle/lets-jam-webapplicatie/blob/583e31b1111cb1e7fbb87b5dc20a554e178f138f/src/lib/atoms/statuslabel.svelte#L124-L133

**Zonder v met**
![image](https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/45001009/de5839e8-f93e-4cd8-9447-50f82e68de46)
![image](https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/45001009/17a77862-6b97-4e41-b37b-9ab2547da01c)

