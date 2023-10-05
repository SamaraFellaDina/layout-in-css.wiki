# Analyseren
Wat moet ik doen voor deze opdracht? Voor deze opdracht ga ik kijken wat voor grid layout ik ga gebruiken voor mijn eigen project. Vorige week had ik al een aantal schetsen gemaakt van het nieuwe idee, hiervoor ga ik nu een schets maken om de grid-layout uit te werken. Dit word gedaan zodat ik meer leer over grid en flexboxen. Ik ga hiervoor een vormgeving uittekenen en uiteindelijk met gemaakte code de uiting uitwerken. 

<img src="https://i.imgur.com/7o4FCIe.png" alt="gegeven voorbeeld" width="400px">

Hierboven zie je de eerste voorbeelden die zijn gegeven. Ik moet in HTML deze voorbeelden gaan namaken. We hadden gekeken naar het grid en hierbij moesten we ook schetsen maken. Echter had ik meer inzicht nodig over hoe ik deze voorbeelden na moest gaan maken 

# Ontwerpen
Ik kwam er niet meteen uit met de schetsen, dus heb ik met wat hulp de eerste paar voorbeelden gemaakt, waarna ik beter de voorbeelden ging begrijpen en duidelijk schetsen heb kunnen maken. 

<img src="https://i.imgur.com/E6t5TDd.png" alt="laout-1" width="400px">

Hier kan je het ontwerp zien van de eerste layout. Ik heb deze met behulp van 2e jaars leerlingen op kunnen zetten, waarna ik het schema begon te snappen


<details>
<summary>Code van Layout-1</summary>

  ```html
    body {
            display: grid;
            grid-gap: .5rem;
          grid-template-columns: 1fr 1fr 5fr 1fr;
          grid-template-rows: 1fr 5fr 1fr;
          grid-template-areas: 
          "top top top top"
          "left left right right"
          "bottom bottom bottom bottom";
          }
    
          header{
            grid-area: top;
          }
    
          main {
            grid-area: right;
    
          }
    
          nav {
            grid-area: left;
    
          }
    
          footer{
            grid-area: bottom;
    
          }
 ```

</details>
  
Hier kan je de code vinden van de eerste layout. Nadat ik deze heb ontworpen samen met de 2e jaars, kon ik beter aan de andere voorbeelden beginnen. Ik heb na het te hebben geoefend duidelijk kunnen zien hoe het grid in elkaar zit. Waarna je het na gaat tekenen zie je hoeveel rijen zijn op de x- en y-as. Hieronder kan je de schetsen zien die ik heb gemaakt. 

<img src="https://i.imgur.com/VSh4z10.png" alt="laout-1" width="400px">


## de ontwerpen
Hier kan je alle layouts vinden die ik heb ontwerpen voor de opdracht https://samarafelladina.github.io/layout-in-css/src/

# Aanpak
Voor mijn proces heb ik dus eerst proberen te schetsen, maar door het uiteindelijk eerst te bekijken met een tweedejaars en het zelf uit te typen, begreep ik de opdracht beter. Waarna ik uiteindelijk de schetsen kon uitpluizen en kon inzien in wat voor grid de elementen bestaan. Deze heb ik uiteindelijk uitgetekend en heb ik alle basic-layouts afgerond. Ook heb ik een aantal advanced-layouts uitgeprobeerd. De eerste drie zijn mij uiteindelijk helemaal gelukt, de rest al snel aardig lastig. 

## Hoe heb je deze code allemaal kunnen maken?
Doordat ik ging meekijken met tweedejaars, kreeg ik de eerste lay-out voor elkaar. Waarna ik dus eigenlijk een soort "skelet" had voor de volgende vormgeving. Ik kon deze code gebruiken als basis. 

<details>
<summary>Code van Layout-1</summary>

  ```html
    body {
            display: grid;
            grid-gap: .5rem;
          grid-template-columns: 1fr 1fr 5fr 1fr;
          grid-template-rows: 1fr 5fr 1fr;
          grid-template-areas: 
          "top top top top"
          "left left right right"
          "bottom bottom bottom bottom";
          }
    
          header{
            grid-area: top;
          }
    
          main {
            grid-area: right;
    
          }
    
          nav {
            grid-area: left;
    
          }
    
          footer{
            grid-area: bottom;
    
          }
 ```

</details>

Hier kan je de code zien, dit is eigenlijk de basis die ik heb gebruikt voor de volgende layouts. Zo heb ik gemakkelijk uiteindelijk de rest kunnen maken.

