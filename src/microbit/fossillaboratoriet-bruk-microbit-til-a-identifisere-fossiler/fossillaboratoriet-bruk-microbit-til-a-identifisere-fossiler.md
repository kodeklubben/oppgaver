---
title: 'Fossillaboratoriet: Bruk Micro:bit til å identifisere fossiler!'
author: marikisfoss
language: nb
---
# Fossillaboratoriet: bruk Micro:bit til å identifisere fossiler! {.intro}

Visste du at Naturhistorisk Museum i Oslo har egne forskere som jobber med å undersøke steiner, mineraler og fossiler? På laboratoriet på Økern i Oslo har de mange spennende maskiner som brukes til undersøkelser - men de bruker også øynene sine til å studere spennende funn fra naturen. Dette gjør de for å lære mer om jordas historie og livet som eksisterte for mange millioner år siden. 

Når forskerne får inn fossiler på laben er en del av jobben deres å finne ut av hvilket dyr eller hvilken plante fossilet kommer fra. Dette gjør de blant annet ved å undersøke fossilet nøye og se etter ulike kjennetegn. Ut fra formen, størrelsen og mønster kan forskerne finne ut av hva slags fossil dette er. 

**I dag skal vi bruke Micro:bit til å undersøke fire ulike fossiler:** 

![Bildebeskrivelse](./fossiler.png)
**Opphavsrett foto:** Naturhistorisk Museum, Universitetet i Oslo

Micro:bit’en skal hjelpe oss med å identifisere fossilene ved å stille oss spørsmål om hvordan de ser ut. Vi må bruke øynene våre for å undersøke fossilene nøye og svare på spørsmålene. Basert på svarene våre skal Micro:bit prøve å finne ut hvilket fossil vi undersøker. Ganske kult, ikke sant? 


**Dette lærer du i oppgaven:**

- Å lage og bruke et beslutningstre som en algoritme.

- Å bruke variabler til å holde styr på informasjon underveis i et program.

- Å bruke vilkår (hvis- og ellers hvis-blokker) og sammenligninger til å ta beslutninger.

- Å programmere knappene på micro:biten til å registrere svar fra brukeren.

- Å bruke LED-panelet til å vise spørsmål og resultater.

- Å bruke bevegelsessensoren (akselerometeret) til å starte en ny undersøkelse.

- Å teste et program med ulike inndata.
# Introduksjon: forberedelser {.activity}

Vi har laget et oppgaveark dere printer ut til elevene deres, med bilder av de fire fossilene de skal identifisere: En ammonitt, en trilobitt, en plante og en haitann. I oppgavearket finner dere også noen fakta om fossilene som kan brukes i undervisningen. 

[Lenke til oppgaveark PDF](https://drive.google.com/file/d/1CZuPQPxToUjDihweezLGEuVQsUjeZTjA/view?usp=sharing)



# Steg 1: Lag et enkelt beslutningstre med tre spørsmål {.activity}

Først skal vi lage et enkelt **beslutningstre** med tre spørsmål. 
Et beslutningstre er en algoritme som hjelper oss med å finne et svar ved å stille spørsmål og ta valg underveis i prosessen. Hvert svar leder deg videre til et nytt spørsmål eller et resultat, helt til du finner svaret du leter etter.  
I denne oppgaven skal beslutningstreet hjelpe oss med å svare på disse tre spørsmålene:
- Har fossilet form som et dyr? 
- Har fossilet et spiralformet skall?
- Er fossilet et avtrykk av en plante?
  
**Her har dere et eksempel på hvordan dette beslutningstreet kan se ut:** 
  ![Bildebeskrivelse](./beslutningstre.png)

  Basert på spørsmålene Micro:biten skal stille oss, kan den gi oss svar på hvilket fossil vi ser på. 

# Steg 2: Opprett prosjekt  {.activity}

- [ ] Gå til [https://makecode.microbit.org ](https://makecode.microbit.org){target=_blank}og opprett nytt prosjekt. Navngi prosjektet **Fossillaboratoriet**! 

- [ ] Slett blokken gjenta for alltid, blokken ved start kan få ligge igjen i programmeringsfeltet.

# Steg 3: Lag spørsmålsvariabelen {.activity}
For at Micro:biten skal kunne stille oss spørsmål gjennom LED-panelet på forsiden må vi først opprette en `variabel`{.microbitvariables} som heter spørsmål. 
- [ ] Dette gjør vi ved å trykke på `Variabler`{.microbitvariables} i menyen og deretter trykke på “`Lag variabel`{.microbitvariables}”.


![Bildebeskrivelse](./variabler-microbit.png)

# Steg 4: Definer de ulike spørsmålene Micro:biten skal stille oss {.activity}
Nå skal vi programmere hvordan Micro:biten skal stille oss spørsmålene fra beslutningstreet. Vi starter med spørsmål nummer en: “Har fossilet form som et dyr?”. Siden skjermen på Micro:biten er veldig liten korter vi ned spørsmålet til “DYR?”. 

- [ ] Vi bruker `ved start`{.microbitbasic}-blokken til å starte koden vår, og legger inn `spørsmålsvariabelen`{.microbitvariables} vår. Vi sier ifra til koden vår at vi nå skal stille spørsmål 1 ved å `sette spørsmål til 1`{.microbitvariables}.
      
![Bildebeskrivelse](./ved-start.png)
- [ ] Deretter skal Micro:bit’en `vise teksten`{.microbitbasic} “DYR?”:
      
![Bildebeskrivelse](./dyr.png)

# Steg 5: programmer knappene til å kunne svare på spørsmålet {.activity}

For at vi skal kunne svare på spørsmålet “DYR?” skal vi bruke knappene til å svare JA eller NEI. For å programmere knappene bruker vi Inndata-blokkene når knapp A trykkes og når knapp B trykkes. 
- [ ] Trekk begge blokkene inn i programmeringsfeltet: 
![Bildebeskrivelse](./a-og-b.png)


# Steg 6: programmer knapp A (JA) - DEL 1 - SVAR PÅ SPØRSMÅL 1 (DYR?) {.activity}
Nå skal vi programmere knapp A, som skal svare JA på alle spørsmålene i beslutningstreet vårt. 

- [ ] Vi starter med å programmere hva som skjer når vi svarer JA på Spørsmål 1 (DYR?): 

- [ ] For at Micro:bit skal vite hvilket spørsmål vi svarer på, trenger vi en logikkblokk som heter `Hvis - så`{.microbitlogic}. Denne finner vi i menyen under “`Logikk`{.microbitlogic}”. Fra samme meny henter du også `sammenligningsblokken (0) = (0)`{.microbitlogic}som legges inni `hvis - så-blokken`{.microbitlogic}:

![Bildebeskrivelse](./hvis-sa.png)
- [ ] Deretter henter vi variabelen spørsmål og legger den inni sammenligningsblokken for å fortelle Micro:biten at vi har svart på spørsmål nummer 1:
    
    ![Bildebeskrivelse](./sporsmal-2.png)

# Steg 6: programmer knapp A (JA) - DEL 2 - STILL SPØRSMÅL NUMMER 2 {.activity}

Nå vet Micro:biten at vi har svart JA på spørsmål 1, og vi ønsker at den skal stille spørsmål nummer 2: Har fossilet et spiralformet skall? 

- [ ] Dette spørsmålet stiller vi ved å spørre “SPIRAL?”. Vi henter på nytt ut `spørsmålsvariabelen`{.microbitvariables} og definerer at vi skal `stille spørsmål`{.microbitbasic} nummer 2.
      
![Bildebeskrivelse](./spiral.png)

Nå er Micro:biten programmert til å stille oss spørsmål 2 (SPIRAL?) når vi svarer JA på spørsmål 1 fra beslutningstreet vårt!

# Steg 6: programmer knapp A (JA) - DEL 3 - SVAR PÅ JA SPØRSMÅL NUMMER 2 OG SPØRSMÅL 3 {.activity}

Det neste steget vil være å programmere hva som skjer når vi svarer JA på spørsmål 2 og spørsmål 3 fra beslutningstreet vårt. Disse spørsmålene skal føre oss frem til svarene “Ammonitt” og “Plante” som er avbildet på fossil-kortene våre. 

- [ ] Vi starter ved å utvide `logikk-blokken`{.microbitlogic} til å inkludere to ekstra`“ellers hvis”-betingelser`{.microbitlogic}, og henter ut to ekstra `sammenligningsblokker (0) = (0)`{.microbitlogic} fra Logikk. Her skal vi legge inn spørsmålsvariablen vår igjen og fylle inn tallene 2 og 3 for å vise hvilke spørsmål fra beslutningstreet vi svarer på. 

Helt til slutt henter vi ut to nye `vis tekst`{.microbitbasic}-blokker og fyller inn svarene `AMMONITT`{.microbitbasic} og `PLANTE`{.microbitbasic}: 


![Bildebeskrivelse](./aminitt-og-plante.png)

Nå har Micro:bitens kode identifisert et fossil og undersøkelsen er ferdig. 
- [ ] Vi avslutter derfor koden til `Knapp A`{.microbitinput} ved å legge til “`Sett spørsmål til 0`{.microbitvariables}” under begge svaralternativene. Dette gjør vi for å nulle ut programmet så vi kan starte undersøkelsene på nytt for neste fossil. 
**FERDIG KODE FOR KNAPP A:**
![Bildebeskrivelse](./ferdig-kode-knapp-a.png)

# Steg 7: PROGRAMMER KNAPP B (NEI) {.activity}

For å programmere `knapp B`{.microbitinput}, som vi skal bruke til å svare NEI på spørsmålene vi blir stilt, gjentar vi mesteparten av stegene vi nettopp har lært for å programmere `Knapp A`{.microbitinput}! 

- [ ] Vi starter med å hente ut `logikkblokkene`{.microbitlogic} og `spørsmålsvariablene`{.microbitvariables}, disse legger vi inn i `Inndata`{.microbitinput}-blokken `Når knapp B`{.microbitinput} trykkes som vi hentet ut i programmeringsfeltet i starten av oppgaven: 
![Bildebeskrivelse](./knapp-b.png)

- [ ] Vi endrer nå tallene til 1, 2 og 3, slik at Micro:biten kan se hvilke spørsmål vi svarer NEI på: 

![Bildebeskrivelse](./nei.png)

**Det neste steget vil være å programmere hva som skjer når vi svarer NEI på spørsmål 1, 2 og 3.** 

# Steg 7: PROGRAMMER KNAPP B (NEI) - DEL 2 - STILL SPØRSMÅL NUMMER 3 {.activity}

Vi starter med å programmere hva som skjer når vi svarer NEI på Spørsmål 1 (DYR?). 

- [ ] Når svaret på spørsmål 1 er NEI, ønsker vi at Micro:biten skal stille oss spørsmål 3 fra beslutningstreet vårt: Er fossilet et avtrykk av en plante? (PLANTE?) 

- [ ] Vi legger derfor til variabel-blokken `sett spørsmål til 3`{.microbitvariables} og stiller spørsmålet PLANTE? ved hjelp av en `vis tekst`{.microbitbasic}-blokk.
![Bildebeskrivelse](./plante-nei.png)

- [ ] For å svare på NEI på spørsmål 2 og 3 henter vi ut to nye vis tekst-blokker og fyller inn svarene TRILOBITT og HAITANN:




# Steg 7: PROGRAMMER KNAPP B (NEI) - DEL 3-  PROGRAMMER SVAR NEI PÅ SPØRSMÅL 2 OG 3 {.activity}

- [ ] For å svare på NEI på spørsmål 2 og 3 henter vi ut to nye `vis tekst`{.microbitbasic}-blokker og fyller inn svarene `TRILOBITT`{.microbitbasic} og `HAITANN`{.microbitbasic}:
   
  
![Bildebeskrivelse](./b-svar.png)
- [ ] Vi avslutter med å legge inn variabelblokkene sett spørsmål til 0 etter Trilobitt- og Haitann-svarene for å avslutte undersøkelsen:
      
![Bildebeskrivelse](./sett-sporsmal-til.png)


# Steg 8: Start undersøkelsen på nytt (still spørsmål 1 på nytt) {.activity}

For å kunne bruke Micro:biten til å identifisere alle fire fossilene på fossil-kortene deres, må vi kunne stille spørsmål 1 på nytt. 
- [ ] Dette gjør vi ved å først hente frem `Når ristes`{.microbitinput}-blokken fra `Inndata`{.microbitinput}. Inn i denne blokken legger vi variabelblokken `Sett spørsmål til 1`{.microbitvariables}:

![Bildebeskrivelse](./nar-ristes.png)

- [ ] Nå skal Micro:biten stille det første spørsmålet fra beslutningstreet på nytt: Har fossilet form som et dyr? (`DYR?`{.microbitbasic}) Vi ønsker også at vi får beskjed om at vi skal undersøke et `NYTT FOSSIL`{.microbitbasic}:

![Bildebeskrivelse](./nytt-fossil.png)

# Steg 9: Last ned koden og undersøk alle fire fossilene med Micro:biten! {.activity}
Nå er programmet klart til å lastes ned på micro:bit'en. For å laste ned koden må du først ha koblet Micro:biten til datamaskinen med en USB-kabel, eller til iPaden med bluetooth. Klikk deretter på Connect device, og Last ned nede til vestre på skjermen. Nå vil koden lastes ned til micro:biten automatisk.

Dersom koden ikke havner på Micro:biten kan du finne koden i nedlastings-mappen og dra filen over på MICROBIT-disken på datamaskinen.

# Komplett kode: {.activity}
![Bildebeskrivelse](./kodefasit.png)
## Lagre spillet {.save}

Vi har laget...

Husk å lagre spillet/programmet ditt. Når du er ferdig kan du klikke på "Legg
ut"-knappen. Da vil det bli lagt ut på Scratch-hjemmesiden din slik at du enkelt
kan dele det med familien og vennene dine.
