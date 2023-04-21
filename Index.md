# Performance Audit
**Voor het onderzoeken van prestaties heb ik de website van Lancia geanalyseerd.
Om deze site te optimaliseren zoom ik in op diverse metrics en adviezen hoe deze websites sneller en ook toegankelijker worden.**

## Lancia

Eerst kopieerde ik de url van lancia en kreeg een overzicht van alle gegevens in een.

<img width="1324" alt="Schermafbeelding 2023-04-19 om 09 18 15" src="https://user-images.githubusercontent.com/89298385/232998093-52b98aac-addf-42f8-a449-d72e812a19d3.png">

Uit de analyse kreeg ik vijf categorieen waarop de website verbetert kan worden op het gebied van performance.

<img width="960" alt="Schermafbeelding 2023-04-19 om 23 41 56" src="https://user-images.githubusercontent.com/89298385/233206559-065f84f8-f470-4456-8382-e707be714b39.png">

Voor het onderzoek zal ik inzoomen op deze vijf metrics om prestaties/performance van een website te optimaliseren:

 * Largest Contentful Paint (LCP)
 * Cumulative Layout Shift (CLS)
 * First Contentful Paint (FCP)
 * Speed Index (SI)
 * Total Blocking Time (TBT)

### Largest Contentful Paint (LCP)

<img width="200" alt="Schermafbeelding 2023-04-19 om 20 44 12" src="https://user-images.githubusercontent.com/89298385/233170557-a9d94ff4-32a9-4229-816d-4421c3f45342.png">

Largest Content Paint houdt in dat de belangrijke content van een site geladen is binnen het liefst 2,5 seconden. 
Het laden laat Pagespeed Insights zien met een filmrol wanneer welk element is ingeladen.

<img width="960" alt="Schermafbeelding 2023-04-19 om 22 37 15" src="https://user-images.githubusercontent.com/89298385/233194227-247407ab-6d8e-4ab3-8c8a-5ae5a064af08.png">

Tevens geeft LCP een advies hoe de site nog beter geoptimaliseerd kan worden. 
In dit geval is het het verminderen van niet gebruikte `css`, `javascript` en het verkleinen daarvan.
Het zou zoals in het onderste voorbeeld zeker een minuut laad tijd kunnen versnellen.

**Oplossing**

Om de LCP te optimaliseren is het niet gebruiken van Javascript een oplossing. Dit kan al een minuut van de laadtijd besparen. In de diagnose zag ik veel Javascript van derden partijen. Ook CSS verwijderen als het geen functie heeft, kan al een wereld van verschil maken.

<img width="960" alt="Schermafbeelding 2023-04-21 om 11 01 57" src="https://user-images.githubusercontent.com/89298385/233594298-a57f6c92-2682-4b40-99ff-ff23eae1a4af.png">

### Cumulative Layout Shift (CLS)

CLS is een metric die de visuele stabilieit in de gaten houd tijdens het laden. Wanneer de pagina nog laadt bestaat de kans dat elementen eventueel kunnen verspringen. Hoe hoger de score, hoe instabieler de site is binnen de `viewport`. 
Lancia heeft een score van 0.009 en is helemaal in orde. 

<img width="200" alt="Schermafbeelding 2023-04-19 om 22 45 37" src="https://user-images.githubusercontent.com/89298385/233196007-e533076a-7c89-4506-8458-96b3ace6f09f.png">

**Potentiele oplossing**

Perfect is het nog niet. Wat nog een mogelijkheid biedt is het meegeven van een `width` en een `height` in de `html`. Ook het bestandsformaat van .png naar .webp kan al veel data besparen. WebP is speciaal door Google ontwikkelt om het web te kunnen voorzien van lage bestandsformaten om het zo voor trage netwerken snel te houden.

<img width="960" alt="Schermafbeelding 2023-04-21 om 11 09 00" src="https://user-images.githubusercontent.com/89298385/233596051-79a40db3-8214-4e44-8391-97db4687e139.png">

### First Contentful Paint (FCP)

FCP lijkt erg op LCP omdat ze allebei de tijd meten wanneer de inhoud is geladen. Het grootste verschil tussen deze metric is dat First Contentful Paint, zoals de naam al zegt, kijkt naar het eerste element dat geladen is. In de onderstaande filmrol is te zien dat dat de `background` is waarin de afbeelding word geladen. 

<img width="960" alt="Schermafbeelding 2023-04-19 om 22 37 15" src="https://user-images.githubusercontent.com/89298385/233194227-247407ab-6d8e-4ab3-8c8a-5ae5a064af08.png">

In de ideale wereld zou de FCP snelheid minder dan 1,8 seconden moeten zijn om goed te kunnen werken. Met een tijd van 4,4 seconden is er nog een hoop werk aan de winkel.

**Oplossing:**

Mogelijke verbeteringen zijn bijvoorbeeld het weghalen van ongebruikte css. 
Vaak geeft de browser aan welke css-sheet geen functie heeft en in html is het mogelijk om meteen de `link` weg te halen uit de `head`.
Bij Javascript zou verkleining een mogelijkheid kunnen zijn om de site te optimaliseren. Een voorbeeld van een Javascript compressie tool is Terser.

https://terser.org 

<img width="960" alt="Schermafbeelding 2023-04-21 om 10 55 18" src="https://user-images.githubusercontent.com/89298385/233592524-04b9be78-9fa7-4cfb-8f27-15dcdd3b4f5e.png">


<img width="200" alt="Schermafbeelding 2023-04-19 om 22 46 49" src="https://user-images.githubusercontent.com/89298385/233196324-90b220a9-2998-4dfe-a5b0-2a8142388c62.png">

### Speed Index (SI)

De speed index, de naam zegt het al, meet de snelheid hoe snel content visueel getoond word tijdens het laden. 

De tijd die maximaal gevraagd word is 3,4 seconden. Langer dan die 3,4 seconden betekent langere laadtijd en verminderde prestaties. 
De speed index van Lancia is 34,1 seconden.

<img width="200" alt="Schermafbeelding 2023-04-19 om 23 34 36" src="https://user-images.githubusercontent.com/89298385/233205284-f2157534-4d3d-4b8a-87d3-6f6a27e39d1d.png">

### Total Blocking Time (TBT)

De total blocking time is de laatste van de vijf metrics en somt alle tijd op tussen de eerste FCP en de tijd tot interactie. 
Deze metric is de enige die milisecondes hanteert en voor een snelle website te zorgen is een maximale tijd van 200 miliseconden vereist.
Totale som van vertraging is 3.880 miliseconden `==` 3,8 seconden.
 
<img width="200" alt="Schermafbeelding 2023-04-19 om 23 40 08" src="https://user-images.githubusercontent.com/89298385/233206233-e12f1632-3cf8-4adb-9f45-d1d02dbb26f0.png">


Bron website:

https://www.lancia.nl/pu-ra-hpe

Bron pagespeed resultaat:

https://pagespeed.web.dev/analysis/https-www-lancia-nl-pu-ra-hpe/5e83z2hu9n?form_factor=mobile