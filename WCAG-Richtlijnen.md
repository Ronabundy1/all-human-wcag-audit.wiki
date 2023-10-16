## Toegankelijkheid

Ik heb een Light test gedaan bij de website https://www.sprintersports.com/nl
Aktiesport en Perry port zijn samengevoegd tot een en hebben onlangs een vrij nieuw website ontwerpen

Light house test heeft een score aangeven van 77%

## Problemen die zijn geconstateerd:

Knoppen hebben geen toegankelijke naam

Waarom dat een probleem is?

Als een knop geen toegankelijke naam heeft, kondigen schermlezers deze aan als 'knop', waardoor de knop onbruikbaar wordt voor gebruikers die afhankelijk zijn van schermlezers.

<img width="694" alt="Schermafbeelding 2023-10-16 115755 incorrect sol" src="https://github.com/Ronabundy1/all-human-wcag-audit/assets/118179932/0d8cca0c-a65b-4258-b0c1-b1e9746e07a9">

<img width="748" alt="Schermafbeelding 2023-10-16 120010 correct sol" src="https://github.com/Ronabundy1/all-human-wcag-audit/assets/118179932/0a1a6024-252b-4827-b88f-956e613dac4a">


Image heeft een als alt naam een reduant tekst

Waarom is dat een probleem?

Gezien de pictogrammarkering <img alt="Home Page"/> zegt de aangrenzende tekst bijvoorbeeld ook "Home Page". In een dergelijk scenario kondigt een schermlezer deze inhoud aan de gebruiker aan als 'Home Page Home Page'. De redundantie is onnodig en mogelijk verwarrend:

<img width="721" alt="Schermafbeelding 2023-10-16 121556 reduant f" src="https://github.com/Ronabundy1/all-human-wcag-audit/assets/118179932/a9da565a-d2bf-4b02-aa8a-96e2cdb51099">

bijvoorbeeld in de code hierboven weergeven is het beter om de alt attribuut leeg te houden


Links hebben geen herkenbare naam

keyboard-gebruikers, zoals gehandicapte gebruikers van schermlezers of mensen die geen muis kunnen gebruiken, kunnen alleen de koppelingen en formulierelementen activeren die programmatische focus kunnen krijgen. Alle gebeurtenissen die exclusief worden geactiveerd door andere soorten focus, bijvoorbeeld onmouseover-gebeurtenissen die afhankelijk zijn van de muisbewegingsfocus, zijn niet toegankelijk voor toetsenbordgebruikers. Alleen koppelingen en formulierelementen krijgen standaard toetsenbordfocus. Pas elementen die geen links of formuliercomponenten zijn aan om focus te krijgen door tabindex="0" toe te voegen.



Aria-id zijn niet uniek

Waarom is dat een probleem:

De waarde van een ARIA-ID moet uniek zijn om te voorkomen dat andere instanties over het hoofd worden gezien door ondersteunende technologieën.

<img width="379" alt="Schermafbeelding 2023-10-16 123553 aria" src="https://github.com/Ronabundy1/all-human-wcag-audit/assets/118179932/15415c89-df7a-4445-baf6-568a02890959">


 


