Welcome to the all-human-wcag-audit wiki!

## Introductie

Ik heb een Lighthouse Accessibility test gedaan op de website van een van mijn favoriete kledingsmerken en hier zijn de resultaten. Ik moet er wel bij vermelden dat de foto's die worden gebruikt op de home pagina bijna elke dag veranderen, dus er kunnen verschillende resultaten komen uit de tests.

![andersson bell website](https://i.imgur.com/Gt5SDtu.png)

Ik heb de website van [Andersson Bell](https://adsb.co.kr/) gebruikt. Dat is een Zuid-Koreaans designer merk en ze maken vooral hele mooie broeken. Op de homepagina van de website is er een keuze tussen de mannen- en vrouwenafdeling, en daarna word je doorgestuurd naar alle producten van het huidige seizoen. Maar daarnaast is er ook een uitklapmenu om naar broeken te zoeken, of de voorgaande collecties van afgelopen jaren. Voor mij is de website goed te gebruiken.

Maar daar was de Lighthouse Accassibility test het niet helemaal mee eens

## Lighthouse testresultaat

![lighthouse testresultaat](https://i.imgur.com/iZs9L5W.png)

Het allereerste wat ik uit de test zag was dat de foto's geen alts bevatten. Dus voor iemand die blind is betekend het dat diegene geen idee heeft wat er op het plaatje te zien valt. Ook zijn sommige li's niet in een parent gezet. Dus zijn ze bijvoorbeeld niet in een ul gezet maar gewoon los. Ik moet ook wel eerlijk zeggen dat sommige dingen die er staan nog een beetje onduidelijk voor me zijn.

## Test met de hand

Als je door de website heen wilt tabben kan dat opzich zonder probleem, alleen wanneer je op het kruisje wilt klikken om het uitklapbare menu weer in te klappen, dan staat de tab niet op het kruisje, wat wel vrij verwarrend is en kan zijn.

![andersson bell klapbaar menu](https://i.imgur.com/5Ylftfe.png)

Wat ik wel weer heel goed vond en wat ik niet had verwacht van te voren was dat wanneer je tabt dan verschijnt er een knop met daarop 'skip to content'. Dan tab je gelijk door naar de content, en dan sla je de zoekbalk, de persoonlijke gegevens tab en het winkelmandje allemaal over. Wat weer tijd kan schelen als je gewoon naar de content van de site wilt kijken.

![skip to content tab](https://i.imgur.com/CREcL79.png)

Maar het tabben door bijvoorbeeld de jeans sectie gaat niet heel spoedig. Zoals in de foto te zien is valt de foto telkens maar voor de helft ongeveer te zien. Wat niet echt cruciaal is wanneer je kleding wilt bekijken.

![jeans tab](https://i.imgur.com/dWT8UGE.png)

Ook valt er bij de collecties niet te tabben. Er zijn daar heel veel foto's te zien van kleding uit de desbetreffende collectie, maar wanneer je er door heen wilt tabben scrol je gelijk door naar de footer, die helemaal onderaan staat. Waardoor je niks van de content te zien krijgt.

### Screenreader test

Ook heb ik een screenreader test gedaan. Ik had NVDA gedownload maar opeens ging hij alles voorlezen wat ik ook maar deed op mijn laptop dat is wel vrij irritant. De website opzich is de website te navigeren met een screen reader. Maar wat wel heel irritant is is het feit dat hij wanneer je bij bijvoorbeeld jeans aan het kijken bent, hij gaat voorlezen wat er op het plaatje te zien valt, en dan is de tekst die onder het plaatje staat precies hetzelfde als wat hij zojuist had voorgelezen. dus hoor je alles twee keer.
Deze test heeft me wel geleerd dat ik heel blij ben dat ik niet blind ben.

## Kleur en contrast test

Over het algemeen zijn de kleurcontrasten wel goed naar mijn mening, het enige wat een echt aandachtspuntje heeft is de titel linksboven.

![kleurcontrast titel linksboven](https://i.imgur.com/6mxKw0f.png)

Daarbij als je naar beneden scrolled, dan gaat de titel mee naar beneden, dus dat betekend dat de titel voor verschillende kleuren achtergrond komt. Dit zorgt er uiteindelijk voor de rode tekst van de titel voor een bruin-rode kleur komt te staan waardoor de kleurcontrast 1:1 is. Ook heb ik met een tweede jaars student gekeken naar hoe dit zo erg zou kunnen zijn en hij heeft me toen geleerd over HSL. Dat staat voor hue, saturation en lightness. Toen hebben we gezien dat de lightness van beide kleuren bijna helemaal overeenkomen. Dat zorgt dus heel erg voor een conflict:

![kleurcontrast titel hsl](https://i.imgur.com/Kvow3oF.png)

Daarentegen zijn de kleurcontrasten van het uitklapbare menu en de iconen van bijvoorbeeld de zoekbalk en de winkelmand wel erg goed:

![kleurcontrast uitklapbaar menu](https://i.imgur.com/85Ctm9w.png) ![kleurcontrast zoekoptie](https://i.imgur.com/VhusYhf.png)

Ik ben zelf begonnen met een eigen, andere versie van de website, die is afgeleid van de Andersson Bell website maar dan in plaats van vol met kleding vol  met dingen van mijn afgelopen tussenjaar. [Hier](https://koeenm.github.io/adsb-site-remake/index.html) is de website, maar dit is nog maar een beginnende fase

#### Feedback

Joost: De kleurcontrast en screenreader waren goed gedocumenteerd, maar leg ook goed uit hoe je in code de problemen kan oplossen. Van zowel de Lighthouse test als de keyboard test. Ook moet ik een beetje vertellen over wat Lighthouse precies is voor als een lezer nieuw is met Lighthouse.
