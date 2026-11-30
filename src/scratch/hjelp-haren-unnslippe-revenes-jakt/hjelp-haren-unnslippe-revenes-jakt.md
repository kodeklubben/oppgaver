---
title: Hjelp haren unnslippe revenes jakt
author: Nora Jeanett Tønnessen
language: nb
---


# Hjelp haren unnslippe revenes jakt! {.intro}
![Bildebeskrivelse](./hare-1.png)


I naturen har vi en balanse mellom rovdyr og byttedyr, der alle spiller hver sin rolle. Haren lever av plantebasert kost, mens reven er avhengig av å jakte på andre dyr for å overleve. At reven jakter på haren er derfor en naturlig del av naturens gang. 



Gjennom millioner av år har rovdyrene og byttedyrene utviklet egenskaper som hjelper dem å overleve. Reven har en svært god luktesans og hørsel, og er flink til å snike seg inn på byttet sitt. Mens haren har lange, kraftige bakben som hjelper den med å løpe raskt og hoppe høyt, og god hørsel som oppdager farer langt unna. 

 I dette spillet skal vi likevel prøve å hjelpe en hare unngå et møte med noen sultne rever! Hvor lenge klarer du å holde haren unna revene? 

**Når vi koder dette spillet skal vi lære:**


- Å bruke koordinatsystemet for å plassere figurer
- Å bruke løkker til å gjenta handlinger
- Å animere figurer med draktbytter
- Å lage variabler for å lagre og endre informasjon
- Å simulere tyngdekraft og bevegelse i hopp
- Å bruke tilfeldige tall for å gjøre et spill mer uforutsigbart
- Å sende og motta meldinger mellom figurer i spillet
- Å programmere figurer til å reagere når de kolliderer med hverandre





# Steg 1: Åpne prosjektet{.activity}

Vi har laget et prosjekt dere skal remikse for å lage spillet. Prosjektet inneholder bakgrunnen og figurene i spillet. 

Trykk på lenken her for å komme inn på nettsiden **[Scratch](https://scratch.mit.edu/projects/1444858581)**


# Steg 2: Få haren til å løpe  {.activity}

For at spillet skal se realistisk ut, skal vi bruke draktene til haren til å animere en løpebevegelse. Under “Drakter” vil du se at haren har to forskjellige drakter. 
Vi starter med å hente ut en`Når grønt flagg klikkes`{.blockevents}-blokk. Når vi starter spillet vil koden til haren begynne å løpe på stedet. Deretter drar vi ut en `gjenta for alltid`{.blockcontrol}-blokk. Denne skal vi koble sammen med en `neste drakt`{.blocklooks}-blokk. 
Test prosjektet! Hva skjer når du nå trykker på grønt flagg? 

Nå beveger haren seg, men veldig raskt! Det vi må gjøre for å fikse dette, er å legge inn en kort pause mellom hvert draktbytte. Det gjør vi ved å hente en `vent () sekunder`{.blockcontrol}-blokk. Her kan dere teste hvor lang pause mellom hvert draktbytte som gjør animasjonen mest flytende. I vårt eksempel bruker vi 0.3 sekunder. 
Koden ser nå slik ut:

![Bildebeskrivelse](./hare-2.png)



# Steg 3: Plasser haren på bakkenivå  {.activity}

For at det skal se ut som at haren løper på bakkenivå må vi bruke koordinatsystemet i Scratch for å plassere haren på riktig sted hver gang spillet starter. 
Derfor henter vi ut en ny `Når grønt flagg klikkes`{.blockcontrol}-blokk og legger den ved siden av koden vi allerede har bygget. Deretter plasserer vi haren ved å hente ut en bevegelsesblokk som heter `gå til x: () y()`{.blockmotion}. Dette er en blokk som plasserer en figur i koordinatsystemet, der x-verdien plasserer figuren på skjermen i enten høyre eller venstre retning og y-verdien plasserer figuren enten opp eller ned på skjermen. Vi velger x-verdien -130 og y-verdien -100. Test hva som skjer når du trykker på grønt flagg nå! 

![Bildebeskrivelse](./hare-3.png)


# Steg 4: Programmer tyngdekraft  {.activity}

Når vi i virkeligheten hopper, vil tyngdekraften sørge for at vi faller ned igjen på bakken. I Scratch har vi ingen naturlig tyngdekraft, så vi må programmere en simulering av tyngdekraften. 
Vi starter med å opprette en `variabel`{.blockcontrol} som skal hete `hoppfart`{.blockcontrol}, som skal bestemme hvor raskt haren beveger seg opp eller ned på skjermen. I dette tilfellet skal variabelen holde styr på farten haren beveger seg med i y-retningen. Denne variabelen skal vi legge under koden fra forrige steg:

![Bildebeskrivelse](./hare-4.png)

For at tyngdekraften skal kunne styre haren gjennom hele spillet, henter vi ut styringsblokken `gjenta for alltid`{.blockcontrol} og legger den under variabelen vår. Deretter henter vi bevegelsesblokken `endre y med ()`{.blockmotion}, som skal hjelpe oss med å få haren vår til å bevege seg oppover og nedover.  I stedet for å skrive et spesifikt tall inn i blokken, henter vi variabelen `hoppfart`{.blockcontrol}. Denne legges inni den hvite boblen.

![Bildebeskrivelse](./hare-5.png)

For at vi skal kunne simulere tyngdekraften, må hoppfarten gradvis reduseres. Derfor finner vi frem variabelblokken `endre hoppfart`{.blockcontrol} med -1 og legger den inni `gjenta for alltid`{.blockevents}-blokken. Hver gang koden inni blokken gjentar seg, vil verdien i `variabelen hoppfart`{.blockcontrol} reduseres med 1. F.eks hvis haren har en hoppfart på 5, vil verdien gradvis dale nedover. 

![Bildebeskrivelse](./hare-6.png)

Test prosjektet og se hva som skjer!

Vi har nå simulert tyngdekraft, og haren faller ned. 


# Steg 5: Få haren til å lande på bakkenivå når den faller ned {.activity}
Tidligere i oppgaven etablerte vi at bakkenivået (y-verdien) i koordinatsystemet var -130. Dette er tallet vi skal bruke i dette steget, for å passe på at haren lander trygt på bakken. 

For at haren skal lande på bakken, må koden hele tiden sjekke om harens y-posisjon er lavere enn -130. Til dette trenger vi en styringsblokk som heter `hvis () så`{.blockcontrol}. Denne kan vi bruke til å sammenligne informasjon, som om plassering av figuren vår. Vi plasserer `hvis () så`{.blockcontrol}-blokken inni `gjenta for alltid`{.blockcontrol}-blokken for at koden skal sjekke informasjonen hele tiden. 
For at blokken skal faktisk kunne sammenligne informasjonen, trenger vi en `operatorblokk`{.blockoperators}. Den vi skal bruke skal sjekke om `y-verdien er større enn -130`{.blockoperators}. 

Koden vår ser nå slik ut:

![Bildebeskrivelse](./hare-7.png)

Det vi har kodet nå, heter et vilkår. Når koden vår kjøres, sjekker programmet hele tiden om haren havner under bakkenivå (y-verdien -130). Hvis dette stemmer, vil vi at haren skal flytte seg tilbake til bakkenivå. Det gjør vi ved å sette inn bevegelsesblokken `sett y til -130.`{.blockmotion} 

Til slutt henter vi ut variabel-blokken `sett hoppfart`{.blockcontrol} til 0 for å stoppe fallbevegelsen og legger den inni `hvis () så`{.blockcontrol}-blokken. 

Nå vil koden se slik ut: 

![Bildebeskrivelse](./hare-8.png)

# Steg 6: Få haren til å hoppe  {.activity}
Vi ønsker å bruke mellomrom-tasten for å få haren til å hoppe. Til dette trenger vi en ny hendelsesblokk - `når mellomrom trykkes.`{.blockevents}

For at haren skal hoppe høyt nok til å hoppe over revene, setter vi `hoppfarten`{.blockcontrol} til `14`{.blockcontrol}. 
![Bildebeskrivelse](./hare-9.png)

## Test koden din {.flag}

Test koden din, og se hva som skjer når du trykker på mellomtastene 

# Steg 7: Dobbelthopp {.activity}

I løpet av spillet skal vi programmere revene til å løpe med ulikt intervall, derfor kan det komme to rever løpende mot haren med kort mellomrom mellom seg. Da kan hoppet vi har programmert være fort til å hoppe over revene.
For å hoppe dobbelt så høyt må vi derfor programmere et dobbelthopp! 

Vi starter med å lage en ny `variabel`{.blockcontrol} som heter `antall hopp`{.blockcontrol}. Denne variabelen skal telle hvor mange ganger haren har hoppet siden den sist var på bakkenivå. 
For at spillet vårt skal kunne gjøre dette må vi gjøre tre endringer i koden vår: Vi må sette `antall hopp`{.blockcontrol}til 0 når spillet starter, hver gang haren lander skal `antall hopp`{.blockcontrol} settes til 0, og haren skal kunne hoppe en gang til `hvis`{.blockevents} `antall hopp`{.blockcontrol} er `under 2.`{.blockoperators}

Kodene til haren vil nå se slik ut:
![Bildebeskrivelse](./hare-10.png)

## Test Spillet ditt! {.flag}
Hopper haren dobbelt? og hva skjer hvis du endrer tallet 2 til 3?


# Steg 8: Få reven til å løpe imot haren {.activity}
Nå som haren kan løpe og hoppe, skal vi programmere revene! 

Revene skal komme løpende fra høyre side av skjermen, mot haren til venstre, og den skal dukke opp igjen på høyre side av skjermen hver gang den har krysset skjermen. 

Trykk på Rev 1-figuren for å starte programmeringen av denne figuren. For at reven skal starte å løpe når vi starter spillet henter vi ut en når `grønt flagg klikkes`{.blockevents}-blokk. Og for at reven alltid skal løpe mot haren trenger vi en `gjenta for alltid`{.blockcontrol}-blokk.

![Bildebeskrivelse](./hare-11.png)

Igjen skal vi bruke koordinatsystemet til å plassere reven på bakkenivå og så langt til høyre på skjermen som den kommer seg, ved å bruke `gå til x: 300 y: -130`{.blockmotion}. Dessverre klarer vi ikke plassere reven helt utenfor skjermen, så vi skal nå bruke en `utseendeblokk`{.blocklooks} som heter `skjul`{.blocklooks} for å gjemme figuren før den begynner å løpe. 

![Bildebeskrivelse](./hare-12.png)

For at reven skal dukke opp igjen og starte ferden over skjermen, bruker vi utseendeblokken `vis`{.blocklooks} og bevegelsesblokken `gli () sekunder til x: () y().`{.blockmotion} Hvor fort reven løper styres av antall sekunder vi plasserer inni bevegelsesblokken, og i vårt eksempel bruker vi 2 sekunder. 

![Bildebeskrivelse](./hare-13.png)

Vi animerer også reven vår på samme måte som vi animerte haren: 

![Bildebeskrivelse](./hare-14.png)

## Test selv! {.flag}

Test prosjektet ditt! Løper reven over skjermen mot haren? Hva skjer når du trykker på mellomrom? Hopper haren? Hva skjer hvis haren treffer reven? 

# Steg 9: Programmer spillet til å være over når haren blir fanget av reven {.activity}

Akkurat nå skjer det ingen ting når reven kommer i kontakt med haren. Men vi vil jo at spillet skal være over når haren ikke klarer å komme seg unna reven. Vi må derfor kode noe som heter en kollisjonsdeteksjon. Dette er en type kode som sjekker om figurene berører hverandre, og som vi kan bruke til å få noe til å skje, som i vårt tilfelle: stoppe hele spillet. 

Hent ut en ny hvis`grønt flagg klikkes`{.blockevents}-blokk og legg den ved siden av de andre kodene til reven. Deretter skal vi hente en ny `styringsblokk`{.blockcontrol} som heter `vent til`{.blockcontrol}. Den forteller spillet at det vi ønsker at skal skje (at spillet stopper) skal `vente`{.blockcontrol} med å skje `til`{.blockcontrol} figuren `berører haren`{.blockmotion}.
For at figurene skal kunne sanse at de kommer i kontakt med hverandre må vi bruke sanseblokken berører (). 

Koden din vil nå se slik ut: 

![Bildebeskrivelse](./hare-15.png)

For at spillet skal stoppe, bruker vi en ny `styringsblokk`{.blockcontrol} som heter stopp alle: 

![Bildebeskrivelse](./hare-16.png)

## Test Selv! {.flag}
Test prosjektet ditt! Hva skjer når haren kolliderer med en rev? Stopper figurene? 

# Steg 10: Få GAME OVER til å dukke opp  {.activity}
Vi avslutter koden med å få figuren “GAME OVER” til å dukke opp når spillet stopper. Akkurat nå ligger GAME OVER helt øverst i feltet for å holde orden i spillefeltet. Det første vi starter med er å plassere figuren midt på skjermen ved å bruke koordinatsystemet. 

Vi henter derfor en `når grønt flagg klikkes`{.blockevents}-blokk og en `gå til x: () y()-blokk`{.blockmotion} og plotter inn x-verdi 9 og y-verdi 2 for å plassere GAME OVER midt på skjermen. Nå ligger GAME OVER i spillefeltet, men vi ønsker ikke at dette skal dukke opp før vi taper spillet. Derfor må vi `skjule`{.blocklooks} figuren også fra start.

![Bildebeskrivelse](./hare-17.png)

For at GAME OVER skal dukke opp igjen, må figurene kunne kommunisere at de har kollidert med hverandre. Dette gjør vi ved at figurene skal `sende meldinger`{.blockevents} til hverandre. 

Gå til Rev 1-figuren og finn koden som inneholder `vent til`{.blockcontrol} `berører hare`{.blocksensing}. I enden av denne koden skal vi legge til en `send melding`{.blockevents}-blokk. Meldingen vi skal sende er “GAME OVER”. 

![Bildebeskrivelse](./hare-18.png)

Gå til GAME OVER-figuren og finn frem hendelsesblokken `når jeg mottar ()`{.blockcontrol} og velg GAME OVER som meldingen figuren venter på å motta. For at figuren skal dukke opp når den mottar meldingen GAME OVER, legger vi til en `vis`{.blocklooks}-blokk.

![Bildebeskrivelse](./hare-19.png)

## Test selv! {.flag}
Test prosjektet! Dukker GAME OVER opp på skjermen hvis reven tar haren? 

# Steg 11: Legg til en ekstra rev! {.activity}

For at spillet vårt skal bli litt vanskeligere, koder vi en ekstra rev. 

For å spare tid, kan vi kopiere kodene fra Rev 1 til Rev 2. Ved å ta tak i kodene i kodefeltet til Rev 1, og dra dem over til Rev 2. Når du holder kodene over figuren vil kanten rundt bli lilla, og du kan slippe. Da vil koden automatisk dukke opp i programmeringsfeltet til Rev 2. 

Gjenta dette for alle kodene. 

![Bildebeskrivelse](./hare-20.png)

## Test selv! {.flag}
Test prosjektet når alle kodene er lastet over. Dukker det opp to rever nå?



# Steg 12: Juster intervallet revene {.activity}
Nå dukker det opp to rever, men revene løper oppå hverandre. Det må vi fikse! 

Derfor går vi til Rev 2 sitt kodefelt og legger til en `skjul`{.blocklooks}-blokk i starten på koden, og `vent 1 sekunder`{.blockcontrol} for å skjule den andre reven. 

![Bildebeskrivelse](./hare-21.png)

Nå vil rev nummer to komme løpende over skjermen ved jevne mellomrom, som rev nummer en. For å gjøre spillet vanskeligere og mindre forutsigbart utvider vi koden med en ekstra `vent () sekunder`{.blockcontrol}-blokk. For å gjøre antall sekunder tilfeldig, henter vi operator-blokken `tilfeldig tall fra 1.5 til 3.5 sekunder`{.blockoperators}. Blokken legger du før vis-blokken i koden:

![Bildebeskrivelse](./hare-22.png)

Nå har du et ferdig spill!

## Utfordring: {.challenge}
For å gjøre spillet vanskeligere kan du justere hvor raskt revene løper og hvor høyt haren hopper. 

## Lagre spillet {.save}

Vi har laget...

Husk å lagre spillet/programmet ditt. Når du er ferdig kan du klikke på "Legg
ut"-knappen. Da vil det bli lagt ut på Scratch-hjemmesiden din slik at du enkelt
kan dele det med familien og vennene dine.
