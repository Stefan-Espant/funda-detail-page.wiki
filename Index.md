## Analyseren

Tijdens het analyseren had ik de contactgegevens van ons studenten doorgemaild aan Lars Schuitema van funda. 
In de eerste instantie had hij het verkeerde mailadres doorgegeven en stuurde ons de juiste door. 

### Debriefing

Omdat het een nieuw project was moesten we een nieuwe debriefing schrijven voor onze opdrachtgever.<br>
Dit was mijn versie:

[Debriefing funda](https://github.com/Stefan-Espant/funda-detail-page/files/10500153/debriefing_210x297.pdf)

## Ontwerpen
Voor het ontwerpen begon ik met het maken van diverse schetsen.



## Bouwen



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

## Integreren


## Testen
Voor het testen heb ik gebruik gemaakt van de tool Google Lighthouse. 
Daaruit kwamen de volgende foutmeldingen eruit:

Ook had ik mijn site door de html validator gehaald. Daar kwamen voornamelijk een reeks waarschuwingen en een bak informatie uit.
De enige fout was een dubbele attribuut van de `buttons`
 
<img width="270" alt="Schermafbeelding 2023-01-25 om 15 44 02" src="https://user-images.githubusercontent.com/89298385/214593421-a9d4f7ee-c300-418c-aa31-208de6a085db.png">



Naast deze twee testen had ik zelf door de site genavigeerd doormiddel van de tab-toets.