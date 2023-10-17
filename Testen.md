# Testfases

De website die ik met lighthouse heb getest is [Uniqlo](https://www.uniqlo.com/nl/en/home)

## Lighthouse Accessibility Test
<img width="473" alt="Screenshot 2023-10-16 at 14 06 00" src="https://github.com/Jason2426/all-human-accessible-website/assets/143999883/e3b2abd4-ef88-4ddb-aa19-61d170db6c1f">

De website die ik met lighthouse heb getest is [Uniqlo](https://www.uniqlo.com/nl/en/home)

## Verbeteringen ❌ 
### Name and labels 

* Buttons do not have a accessible name 

Screenreaders zullen de buttons zonder naam oplezen als 'button'. Voor mensen die afhankelijk zijn van de screenreader zal de site ongebruikelijk zijn en de gebruiker heeft geen idee waar de button dan voor is.

Oplossing : Bijpassende namen aan de buttons geven zodat de gebruiker weet waarvoor de button er is. 


* Images do not have a [alt] attribute 

Bij dit geval zal de screenreader niet goed beschrijven wat voor image er op de site staat, waardoor bijvoorbeeld een visueel gehandicapte niet weet wat er op de site staat. 

Oplossing : Een bijpassende tekst als alt attribuut toevoegen zodat de gebruiker weet wat er op de site staat. 

### Best practices 

* Disabling zooming is problematic for users with low vision who rely on screen magnification to properly see the contents of a web page.

Alleen op de homepage kun je niet inzoomen, op de rest van de pagina's wel. 

Oplossing : Gebruikers kunnen laten in en uit zoomen op alle paginas, bij dit geval ook de homepage.

### Contrast 

* Background and foreground colors do not have a sufficient contrast ratio.

Er is een bepaalde ratio waaraan iedere website zou moeten voldoen zodat alles leesbaar is voor bijna iedereen, dit heeft te maken met contrasten van de achtergrondkleur en de tekst kleur. De ratio moet minimaal 4:5:1 zijn voor kleine tekst en 3:1 voor grotere tekst. 

Oplossing : Kleur contrast aanpassen. Tekstkleur of achtergrondkleur.

### Goede uitkomsten ✅ 

* <html> element has a [lang] attribute

> Als de site geen 'lang' attribuut zou hebben dan gaat de screenreader ervan uit dat de standaardtaal de gekozen taal is van de screenreader. Als de pagina niet in de standaardtaal is van de screenreader dan is er een mogelijkheid dat het de tekst niet goed kan oplezen. 

* Heading elements appear in a sequentially-descending order

> Geeft een semantische structuur weer, maakt de site beter navigeerbaar en maakt het makkelijker te begrijpen voor ondersteunende technologieen zoals screenreaders, keyboards en eyetrackers.

## Handmatige tests 

### Keyboard keypoints

* Outline 

> Er is wel een outline bij de logo's en buttons maar niet bij de categorieeen. Bij categorieeen zie je een rood streepje onder de tekst, hetzelfde als je er over heen hovered met touchpad. Er zijn wel super veel categorieeen op de website waardoor het lang kan duren voordat diegene de knop of categorie kan aanklikken die hij/zij wilt ✅ 
* Tabbing works in a logical order 

> Ja het tabben werkt in een logische volgorde en slaat geen items over ✅ 

* Non-interactive content (e.g., headings) should avoid being focusable.

> Klopt de header zichzelf is geen interactief element dus die kun je niet selecteren bij het tabben. Ook de achtergrondvideo/foto kun je niet selecteren ✅ 


### Screenreader keypoints 

* All images have a proper `alt` text 

> Nee, ik heb met de browser inspector gekeken of wat images (ook op andere pagina's) een alt attribuut hebben maar die hebben ze niet. Ik kan begrijpen dat er mega veel foto's op de site staan en veel werk zou zijn maar mensen met een visuele beperking zullen werkelijk geen idee hebben hoe iets er dan ongeveer uit ziet ❌  

* Custom controls bij de aria-labels.

> //

* Reads elements in a logical order 

> Ja de screenreader van Mac leest alles in een logische volgorde ✅ 

## Interactive elements should be recognizable 

* Interactive elements like links and buttons should indicate their purpose and state

> Ja, als je door de site heen wilt tabben kun je dus duidelijk zien welk element geselecteerd is. Ook met de screenreader van Mac kan je het duidelijk zien ✅ 

* Similar to the focus requirement, interactive elements like links and buttons require a hover state

> Ja en nee. Bijna alle elementen in de navigation bar hebben een hoverstate. Een aantal niet waaronder de searchbar. Een paar buttons op de rest van de pagina hebben wel een hoverstate maar niet super zichtbaar, kan beter aangepast worden naar een zichtbare kleur. 

## Take advantage of headings and landmarks

* Proper use of h1-h6 hierarchy

> Er word geen goed gebruikt gemaakt van de h1-h6 hierarchy, bij de inspector zie ik geen h1's of tekst elementen gebruikt worden. 

* Use landmark elements and roles so users can bypass repetitive content

> Nee er worden bijna alleen maar divs gebruikt en er worden geen aria roles gegeven aan de divs. Ze hebben wel de header en footer als <header> en <footer> in de code gezet. 

* Avoid the usage of the role application 

> / 

## Conclusie 

Er is genoeg ruimte voor verbeteringen maar voor mensen met een visuele beperking is de site nog oke te gebruiken

 








