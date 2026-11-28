---
title: Lag en seismograf med Micro:bit!
author: marikisfoss
language: nb
---
![Bildebeskrivelse](./seismograf-3.png)

# Lag en seismograf med Micro:bit!  {.intro}

En stor del av naturhistorien handler om hva som skjer under bakken. Jordens ytterste lag er delt inn i plater som stadig er i bevegelser, som har gjennom millioner av år formet landskap, flyttet kontinenter, skapt vulkanutbrudd og jordskjelv med sine bevegelser. 

Geologi er navnet på læren om jordens oppbygning, historie og prosesser. For å forske på hva som skjer under bakken, bruker geologer blant annet et instrument som heter seismograf. Denne registerer vibrasjoner i bakken, og kan brukes til å oppdage og måle styrken på jordskjelv.

I denne oppgaven skal vi lære hvordan vi kan bruke den innebygde bevegelsessensoren til Micro:bit til å programmere vår egen versjon av en seismograf. I løpet av oppgaven skal vi undersøke hvordan vi kan bruke programmering til å registrere, måle og visualisere vibrasjoner. 

**I denne oppgaven skal du lære:**

- [ ] Å programmere akselerometeret til Micro:bit

- [ ] Å hente inn og behandle data fra sensorer

- [ ] Å bruke variabler, løkker og matematiske operatorer

- [ ] Å bruke vilkår og grenseverdier

- [ ] Å visualisere målinger i en graf

- [ ] Å gjennomføre eksperimenter og tolke måleresultater

# Steg 1: bli kjent med Micro:bitens akselerometer {.activity}

Micro:biten har et aksellerometer, en sensor som måler akselerasjon i tre forskjellige retninger (x, y og z) og kan brukes til å registrere bevegelser og måle helninger i bestemte retninger. I den første delen av oppgaven skal vi utforske hvilke verdier akselerometeret registrerer når vi beveger Micro:biten. 

- [ ] Vi starter med å åpne et nytt prosjekt i Makecode: [https://makecode.microbit.org/](https://makecode.microbit.org/)

- [ ] Gi prosjektet navnet Seismograf.

- [ ] Vi starter med å slette `Ved start`{.microbitbasic}-blokken

- [ ] Vi ønsker at Micro:biten skal ta nye målinger gjennom hele programmet. Derfor beholder vi `Gjenta for alltid`{.microbitbasic}-blokken. 

- [ ] Gå til kategorien Inndata og hent ut blokken `akselerasjon (mg) x`{.microbitinput}. Vi ønsker å måle styrke, og for å velge styrke klikker vi på pilen ved siden av x’en. 
For å vise verdien akselerometeret registrerer, henter vi ut blokken `vis tall`{.microbitbasic} fra `Basis`{.microbitbasic}-kategorien, og legger akselerometerblokken inn i `vis tall`{.microbitbasic}-blokken:


    ![Bildebeskrivelse](./gjenta-akselerasjon.png)

## Test prosjektet ved å laste ned prosjektet til en Micro:bit: {.flag}
Nå er programmet klart til å lastes ned på micro:bit'en. For å laste ned koden må du først ha koblet micro:biten til datamaskinen med en USB-kabel, eller til iPaden med bluetooth. Klikk deretter på **Connect device**, og **Last ned** nede til vestre på skjermen. Nå vil koden lastes ned til micro:biten automatisk.

  Dersom koden ikke havner på micro:biten kan du finne koden i **nedlastings-mappen** og dra filen over på **MICROBIT-disken** på datamaskinen.

- [ ] Legg Micro:biten på bordet og se hvilket tall som dukker opp på skjermen. Så løfter du opp micro:biten og beveger den i forskjellige retninger. 
- [ ] Hvilket tall viser Micro:biten når den ligger helt stille? Og hva skjer med tallet når du beveger Microb:iten?

# Steg 2: Beregn størrelsen på bevegelsene {.activity}
Når den ligger helt stille registrerer Micro:biten en verdi på ca. 1000. Dette er fordi akselerometeret registrerer jordens tyngdekraft! 

Siden vi skal prøve å registrere og visualisere rystelser i bakken, ønsker vi å undersøke hvor mye målingene våre avviker fra denne verdien. For at vi skal kunne gjøre dette må vi trekke fra 1000 fra verdien akselerometeret Micro:biten registrerer. Resultatene skal vi lagre i en variabel. 

- [ ] Start med å slette `vis`{.microbitbasic}`(akselerasjon (mG) styrke)`{.microbitinput} fra `Gjenta for alltid`{.microbitbasic}-blokken. Denne trenger vi ikke lenger. 
- [ ] Gå til kategorien `Variabler`{.microbitvariables} og finn `lag en variabel`{.microbitvariables}. Denne skal vi kalle Rystelse, fordi variabelen skal lagre hvor kraftige rystelser Micro:bitens akselerometer registrerer.
- [ ] Hent ut blokken sett `Rystelse til (0)`{.microbitvariables} fra kategorien `Variabler`{.microbitvariables} og plasser denne inni `Gjenta for alltid`{.microbitbasic}-blokken.

![Bildebeskrivelse](./gjenta-rystelser-2.png)

Når vi trekker fra 1000 fra akselerasjonsmålingen, vil vi kunne få positive og negative tall. Hvis akselerometeret måler f.eks 800, vil resultatet bli -200. Vi er derimot bare interessert i hvor stort avviket fra 1000 er, uansett om resulatet er positivt eller negativt. Derfor skal vi bruke noe som heter absoluttverdi. Absoluttverdien av både -200 og 200 er 200. 

- [ ] Gå til kategorien `Matematikk`{.microbitmath} og finn blokken `absoluttverdien av (0)`{.microbitmath}. Denne skal vi plassere i stedet for tallet 0 i variabelblokken `Sett (Rystelse) til (0)`{.microbitvariables}.


![Bildebeskrivelse](./absoluttverdi.png)
For at Micro:biten skal kunne trekke fra verdien vi registrerer som følge av tyngdekraften, trenger vi en ekstra matematikk-blokk. 
- [ ] Gå til kategorien `Matematikk`{.microbitmath} og finn blokken `(0) - (0)`{.microbitmath}. Denne skal plasseres i stedet for tallet 0 i `absoluttverdi`{.microbitmath}-blokken:
      
![Bildebeskrivelse](./absoluttverdi-minus.png)

- [ ] Matematikkblokken `(0) - (0)`{.microbitmath} skal hjelpe oss med å trekke fra tyngdekraftens verdi (1000). Derfor legger vi inn verdien 1000 til høyre for =-tegnet, og henter blokken `akselerasjon (mG) x`{.microbitinput} fra `Inndata`{.microbitinput}-kategorien. Denne legger vi til venstre for =-tegnet. 

![Bildebeskrivelse](./absoluttverdi-minus-akselerasjon.png)

- [ ] For å vise frem verdien av rystelsen, henter vi ut en vis tall-blokk fra basis-kategorien. Denne legger vi inn under sett Rystelse til-blokken.
      
![Bildebeskrivelse](./minus-1000.png)

## Test prosjektet! {.flag}
- [ ] Last ned det nye programmet til micro:biten og se hva som skjer når du legger den på bordet igjen. Tallet på skjermen skal nå være nærmere 0 når Micro:biten ligger stille.

- [ ] Prøv å bevege Micro:biten forsiktig og se hva som skjer med verdien.

- [ ] Prøv deretter å riste litt kraftigere på Micro:biten.

- [ ] Hvordan påvirker dette målingene?

# Steg 3: Visualiser rystelsene på skjermen {.activity}
Det er litt vanskelig å følge med på LED-lysene på Micro:biten, siden tallene på målingene er så store. For å vise hvor kraftige rystelsene er, kan vi bruke LED-lysene til å vise hvor kraftige rystelser den registrerer. Jo flere lys som lyser opp, desto kraftigere er rystelsene Micro:biten registrerer. 

- [ ] Start med å slette `Vis tall`{.microbitbasic}`(rystelse)`{.microbitvariables}-blokken. Den trenger vi ikke lenger!
- [ ] Gå til `LED`{.microbitled} i menyen og hent ut blokken `plot bar graph of () up to ()`{.microbitled}. Denne blokken legger vi nederst i `gjenta for alltid`{.microbitbasic}-blokken.
- [ ] Hent ut blokken `Rystelse`{.microbitvariables} fra `Variabler`{.microbitvariables}-kategorien og erstatt det første 0-tallet i `LED-blokken`{.microbitled} med denne. Det andre 0-tallet erstatter vi med 1000. Dette bestemmer hvilken verdi som skal til for at stolpediagrammet fylles opp.
      
![Bildebeskrivelse](./plot-bar-graph.png)

Programmet vårt vil nå kunne visualisere rystelsene gjennom et stolpediagram som vises på denne måten: 


![Bildebeskrivelse](./rystelser-bilde.png)

## Test prosjektet! {.flag}

- [ ] Last ned programmet til Micro:biten og plasser den på bordet.
- [ ] Bank forsiktig i bordplaten og se om Micro:biten klarer å visualisere rystelsene.
- [ ] Prøv å bank kraftigere for å se om målingene endrer seg. 
- [ ] Prøv å juster tallet 1000 i stolpediagram-blokken ned til 500, og se hva som skjer med stolpediagrammet når du laster ned koden på nytt.
- [ ] Har målingene blitt mer følsomme, eller er det bare måten vi viser målingene på som har endret seg? 

# Steg 4: Send målingene til datamaskinen {.activity}
Når forskere bruker slike instrumenter til å registrere jordskjelv, ønsker de å undersøke hvordan bevegelsene utvikler seg over tid. Slik Micro:biten er programmert nå, kan vi se hvor kraftige rystelser som Micro:biten måler, så har vi ingen mulighet til å se de tidligere målingene. Derfor skal vi nå sende målingene fra Micro:biten til datamaskinen, slik at vi kan vise dem frem i en graf. Dette kalles seriell kommunikasjon. 

- [ ] Trykk på **Avansert** i blokkmenyen - her finner vi en kategori som heter `Serieport`{.microbitserial}. 
Finn frem blokken som heter `serieport skriv verdi (x) = (0`{.microbitserial}) denne plasseres under `stolpediagram`{.microbitled}-blokken i koden vår. 


![Bildebeskrivelse](./serieport.png)


- [ ] Erstatt (x) med teksten rystelse, og hent ut variabelblokken Rystelse. Denne legges inn i koden i stedet for 0:

![Bildebeskrivelse](./serieport-rystelse.png)

- [ ]  For å legge inn en kort pause mellom hver måling, henter vi ut en pause-blokk fra basis, og ber Micro:biten vente 50 ms før neste måling.
    
    ![Bildebeskrivelse](./serieport-rystelse-pause.png)

I ett sekund går det 1000 millisekunder, så med en pause på 50 millisekunder kan Micro:biten registrere opp til 20 målinger i sekundet, avhengig av hvor lang tid resten av koden bruker. 

## Test prosjektet! {.flag}
- [ ] Last ned programmet og overfør det til Micro:biten. **La Micro:biten være koblet til datamaskinen med USB-kabelen, for å kunne sende målingene tilbake til Makecode-nettsiden.** 
- [ ] Når Micro:biten er koblet til datamaskinen via ledningen, vil det dukke opp en knapp under simulatoren som lar deg åpne **datasimulatoren**. Trykk på denne for å se målingene fra Micro:biten i en graf. 
- [ ] Nå kan du legge Micro:biten på bordet og vente noen sekunder før du banker i bordet. Klarer du å se i grafen at det oppstår rystelser?

![Bildebeskrivelse](./seismograf-2.png)


# Steg 5: Lag en jordskjelvalarm {.activity}

Nå som Micro:biten kan registrere rystelser, kan vi programmere den til å varsle oss hvis den registrerer kraftige rystelser. For å få dette til, må vi sette en grenseverdi for hvor kraftige rystelsene må være for å utløse alarmen. 
Dersom dere har tilgang på Micro:bit V2 kan dere kode en lyd som alarm, og dersom dere har tilgang på Micro:bit V1 kan dere kode inn et symbol som dukker opp på LEDlysene som en alternativ varsling.
- [ ] Til dette må vi bruke en `logikkblokk`{.microbitlogic}, som kan sammenligne data for oss. Logikkblokken vi skal bruke heter `hvis (sann) så`{.microbitlogic}, og den legger vi i en separat `gjenta for alltid`{.microbitbasic}-blokk.
      
![Bildebeskrivelse](./gjenta-for-alltid-hvis-sann-2.png)
- [ ] For at logikkblokken skal kunne bruke dataen vi måler, må den kunne sammenligne målingene med grenseverdien for varsling. Vi henter derfor sammenligningsblokken `(0) > (0)`{.microbitlogic} inni logikkblokken `hvis (sann) så`{.microbitlogic}, putter inn `Rystelse`{.microbitvariables}-blokken til venstre for krokodilletegnet og grenseverdien til 500 til høyre.
      
![Bildebeskrivelse](./hvis-sann-rystelse-500.png)

For å symbolisere at alarmen går på V1-Micro:bit legger vi inn et `utropstegn`{.microbitbasic} som varsling:

![Bildebeskrivelse](./jordskjelvalarm.png)

## Last ned koden på nytt og test programmet!{.flag}
**Hva skjer nå?** 
Koden vår sier nå at Micro:bit’en alltid skal gjenta alt vi har kodet - derfor blir det kaos på LED-skjermen! Så - for å rydde opp i dette, må vi flytte litt rundt på ting. 

# Steg 6: Flytt stolpediagrammet til ny kodeblokk {.activity}

- [ ] Først klikker vi på pluss-tegnet nederst i `logikkblokken`{.microbitlogic} vår. Da dukker det opp en ny del av blokken: `ellers`{.microbitlogic}. Ved å bruke denne blokken, kan vi skille mellom hva som skjer når målingen av rystelser er høye, og hva som skjer når de er lave. 
- [ ] Vi flytter `stolpediagram`{.microbitled}-blokken fra vår andre `Gjenta for alltid`{.microbitbasic}-kode og flytter den inn i `ellers`{.microbitlogic}-delen av `Logikk-blokken`{.microbitlogic}:


![Bildebeskrivelse](./hvis-sa.png)

**Last ned prosjektet på nytt og test om LED-displayet nå skiller mellom stolpediagrammet og jordskjelvvarslingen.**

Dersom du har tilgang på V2 Micro:bit kan du utvide koden til å spille av en tone ved å legge en musikk-blokk under utropstegnet: 

![Bildebeskrivelse](./tone.png)


# Test den ferdige seismografen din! {.activity}

Gratulerer, du har nå laget en forenklet versjon av en seismograf, som også fungerer som en jordskjelvalarm! Det er på tide å ta på seg forskerhatten og gjennomføre noen eksperimenter!

- [ ] **Plasser Micro:biten på et bord og undersøk følgende:**
- [ ] Hva skjer med målingene når du banker med ulik styrke i bordplaten?
- [ ] Har det noe å si hvor langt unna Micro:biten du banker?
- [ ] Hva skjer med målingene dersom du plasserer Micro:biten på ulike underlag, for eksempel en bok eller en sammenbrettet genser?
- [ ] Klarer du å lage tre forskjellige rystelser og finne igjen alle tre i grafen?
- [ ] Hvor små rystelser klarer du å registrere med seismografen din?
