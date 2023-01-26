## Analyseren

Tijdens het analyseren had ik de contactgegevens van ons studenten doorgemaild aan Lars Schuitema van funda. 
In de eerste instantie had hij het verkeerde mailadres doorgegeven en stuurde ons de juiste door. 

### Debriefing

Omdat het een nieuw project was moesten we een nieuwe debriefing schrijven voor onze opdrachtgever.<br>
Dit was mijn versie:

[Debriefing funda](https://github.com/Stefan-Espant/funda-detail-page/files/10500153/debriefing_210x297.pdf)

## Ontwerpen
Voor het ontwerpen begon ik met het maken van diverse schetsen.<br>
De eerste schetsen waren voor de iconen. Ik wilde de atomic design methode hanteren om eerst een reeks iconen te ontwerpen voor mijn interface.
<br>
<img width="202" alt="Schermafbeelding 2023-01-25 om 16 21 55" src="https://user-images.githubusercontent.com/89298385/214603011-520371fb-3488-474b-a949-d220ea26d8c4.png">
<br><br>
Vervolgens ontwierp ik voor mobiel een visuele impressie.<br>
Het doel was mobile-first te hanteren, zodoende begon dat ook tijdens de ontwerpfase.
<br>
<img width="150" alt="Schermafbeelding 2023-01-25 om 16 21 51" src="https://user-images.githubusercontent.com/89298385/214603002-00032a89-f30b-40e3-baf0-f2920351d0bc.png">
<br><br>
Daarna maakte ik een ontwerp voor tablet.<br>
Mobile-first is stap voor stap een groter ontwerp maken.
<br>
<img width="197" alt="Schermafbeelding 2023-01-25 om 16 21 47" src="https://user-images.githubusercontent.com/89298385/214602993-ad59bf11-328b-48e5-af42-911db58f538f.png">
<br><br>
Tot slot maakte ik ook twee schetsen voor een desktop variant. Omdat het huidige ontwerp er relatief vrij statisch eruit zag, maakte ik deze meer `fluid` en dynamisch met diverse vlakken die overlapte. Dit zou uiteindelijk terug keren in de code.
<br>
<img width="443" alt="Schermafbeelding 2023-01-25 om 16 22 04" src="https://user-images.githubusercontent.com/89298385/214603017-80e18229-b7a2-475e-aded-f46545bcdb29.png">
<br><br>
Naast de traditionele schetsen maakte ik ook een `breakdownschets` met blokken hoe het er in code eruit zou komen te zien.<br>
Ik maak het semantisch door middel van unieke waardes. tevens gaf ik met de kleur geel aan welke `media-query` daaraan verbonden was.
<br>
<img width="800" alt="Schermafbeelding 2023-01-25 om 16 22 21" src="https://user-images.githubusercontent.com/89298385/214603025-df9c6792-bb82-42db-a19b-9fdb168b3c79.png">


## Bouwen

### html
De html was een pagina met content en informatie over een pand wat te koop staan.<br>
Deze sprint ontdekte ik een aantal nieuwe elementen. De description list `<dl>`, de description title `<dt>` & tot slot de description detail `<dd>`. Deze had ik gebruikt voor de kermerken van het huis, oftewel de USP wat dit perceel uniek maakt.
<br>
Hieronder een voorbeeld hoe dat in de code eruit ziet:

```html
        <section class="features">
            <h2>Kenmerken</h2>
            <article>
                <h3>Overdracht</h3>
                <dl>
                    <dt>Vraagprijs</dt>
                    <dd>€ 700.000 kosten koper</dd>
                    <dt>Vraagprijs per m²</dt>
                    <dd>€ 3.608</dd>


                    <dt>Aangeboden sinds</dt>
                    <dd>10 januari 2023</dd>
                    <dt>Status</dt>
                    <dd>Beschikbaar</dd>
                    <dt>Aanvaarding</dt>
                    <dd>In overleg</dd>
                </dl>
            </article>
```

### css
Voor de css begon ik gelijk met een sectie voor alle `custom-properties` om herhaling in mijn code te voorkomen.<br>
Zo heb ik een aantal properties gemaakt voor: animaties, kleuren & ruimtes. 

Zie hieronder het resultaat:

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

:root {
  /* Animation */
  --a-start: 0.2s;
  --a-default: 0.3s;
  --a-medium: 0.6s;
  --a-large: 1s;
  --a-x-large: 2s;
  --cubic-bezier: cubic-bezier(0, 0.3, 1, 0.3);


  /* Border-radius */
  --br-default: 1em;
  --br-round: 50%;


  /* colors */
  --c-primary: #f7a100;
  --c-primary-50: #fdc25c;
  --c-primary-0: #f8e4c1;
  --c-secundary: #0071b3;
  --c-secundary-100: #003858;
  --c-secundary-75: #84baf5;
  --c-secundary-50: #d4e9ff;
  --c-secundary-0: #e7f0fa;
  --c-default: #fff;
  --c-invert: #333;


  /* Space defaults */
  --em-micro: 0.2em;
  --em-small: 0.5em;
  --em-midsmall: 0.75em;
  --em-default: 1em;
  --em-medium: 2em;


  /* Shadow */
  --shdw-default: 0px 1px 7px rgba(0, 0, 0, 0.1),
    0px 4px 5px -2px rgba(0, 0, 0, 0.12),
    0px 10px 15px -5px rgba(0, 0, 0, 0.2);


  /* width */
  --w-full: 100%;
  --w-halffull: 75vw;
  --w-half: 50vw;
  --w-third: 33vw;
  --w-quarter: 25vw;
}

::selection {
  background-color: rgba(247, 161, 0, 0.33);
  color: var(--c-invert);
}
```

Ook had ik wat Javascript aangemaakt in mijn project. <br>
Zo had ik een aantal instellingen geschreven voor twee dialogs, een carousel met thumbnails en een script voor een kleurcontrast button.
Zie hieronder het voorbeeld:

```js
// Button for increasing contrast

const increaseContrast = document.querySelector('body')
const contrastButton = document.querySelector('#contrast-increaser')

contrastButton.addEventListener('click', () => {
    increaseContrast.classList.toggle('increase-contrast');
})
```

## Integreren

Voor deze sprint heb ik circa 25 workflows gedraaid.

## Testen
Voor het testen heb ik gebruik gemaakt van de tool Google Lighthouse. 
Daaruit kwamen de volgende score eruit:

<img width="440" alt="Schermafbeelding 2023-01-26 om 11 46 03" src="https://user-images.githubusercontent.com/89298385/214817579-bc0885c2-dcff-401c-96b9-fd87b0987d11.png">

Het bleek dat het kleurcontrast niet aan het WCAG AAA-niveau.
Daarop onderzocht ik de kleuren met het programma Color Contrast Analyzer.

<img width="320" alt="Schermafbeelding 2023-01-26 om 10 09 28" src="https://user-images.githubusercontent.com/89298385/214817785-e7060b24-5be5-4f64-8178-56d07ae61fa3.png">
<img width="320" alt="Schermafbeelding 2023-01-26 om 10 08 52" src="https://user-images.githubusercontent.com/89298385/214817772-442f8b14-6446-4b4f-9d89-85e032a41bc0.png">
<br>
Dit wist ik op te lossen met nieuwe kleurwaardes:
<br>

<img width="320" alt="Schermafbeelding 2023-01-26 om 12 06 03" src="https://user-images.githubusercontent.com/89298385/214820981-14f42dd5-91c3-4bac-9143-b07593db70fd.png">

<img width="320" alt="Schermafbeelding 2023-01-26 om 12 06 13" src="https://user-images.githubusercontent.com/89298385/214820997-42b77ef2-e5fe-4430-9d41-a7b63c36e087.png">




Ook had ik mijn site door de html validator gehaald. Daar kwamen voornamelijk een reeks waarschuwingen en een bak informatie uit.
De enige fout was een dubbele attribuut van de `buttons`
 
<img width="270" alt="Schermafbeelding 2023-01-25 om 15 44 02" src="https://user-images.githubusercontent.com/89298385/214593421-a9d4f7ee-c300-418c-aa31-208de6a085db.png">



Naast deze twee testen had ik zelf door de site genavigeerd doormiddel van de tab-toets.