# Testfases

### WCAG Audit 
De website die ik met lighthouse heb getest is [Uniqlo](https://www.uniqlo.com/nl/en/home)

## Lighthouse Accessibility Test
<img width="473" alt="Screenshot 2023-10-16 at 14 06 00" src="https://github.com/Jason2426/all-human-accessible-website/assets/143999883/e3b2abd4-ef88-4ddb-aa19-61d170db6c1f">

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






