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


# Aanpak