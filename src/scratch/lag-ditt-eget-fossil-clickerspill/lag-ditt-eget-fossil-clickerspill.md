---
title: Lag ditt eget fossil-clickerspill!
author: marikisfoss
language: nb
---

# Lag ditt eget fossil-clickerspill! {.intro}
**I denne oppgaven skal vi bli fossiljegere!** 

Et fossil er spor fra dyr og planter som tidligere har levd på planeten vår. De fossilene vi kanskje best kjenner til er dinosaurskjelett eller tenner, men man kan også finne fossiler av forhistoriske blekkspruter (kalt ammonitter), skjell fra havet og planter. 

For at biologisk materiale skal bli til et fossil, må det raskt bli dekket av finkornet materiale, f.eks leire eller sand, slik at det ikke kommer luft og fuktighet til - da vil det råtne og ikke bli til et fossil. 

Noen typer fossiler kan ligge løst under bakken, mens andre fossiler må man hakke løs fra stein og fjell. Vi skal bruke Scratch til å lage en ny versjon av et spill dere kanskje kjenner til fra før: “Cookie-clicker”. I vårt spill skal vi klikke oss gjennom flere lag med jord, for å finne ulike fossiler. 

**Dette lærer du i oppgaven:**
- Å bruke variabler til å lagre og telle informasjon.
- Å bruke hendelser til å få figurer til å reagere på museklikk.
- Å bruke vilkår (hvis-blokker) og operatorer til å bestemme når noe skal skje.
- Å endre figurenes størrelse, synlighet og utseende ved hjelp av kode.
- Å bruke lydeffekter i spill.
- Å gjenbruke kode på flere figurer.
- Å teste og videreutvikle et spill.

# Forberedelser: hent prosjektet i Scratch {.activity}

**Følg denne lenken for å remikse prosjektet med figurene og bakgrunnen du trenger for å lage dette spillet:**
[https://scratch.mit.edu/projects/1444872547 ](https://scratch.mit.edu/projects/1444872547)  

**I dette prosjektet finner du fem forskjellige fossil-figurer og fem ulike jordhauger som ligger oppå fossilene:**

![Bildebeskrivelse](./header-fossiloppgave.png)

# Steg 1: Vi starter med å definere en variabel {.activity}

En variabel fungerer litt som en liten huskelapp i en kode, som gjør at vi kan lagre informasjon som kan endre seg underveis. I dette spillet skal vi bruke variabler til å telle hvor mange ganger vi har klikket på jordhaugene, og for å få de til å bli mindre og mindre jo flere ganger vi klikker på dem. 

- [ ] For å lage en variabel går vi inn i menyen og finner `Variabler`{.blockdata} deretter trykker vi på `Lag en variabel`{.blockdata}: 

![Bildebeskrivelse](./variabler.png)

- [ ] Variabelen vår kaller vi “**antall klikk**”:

![Bildebeskrivelse](./variabel1.png)

Nå vil det dukke opp en forhåndsvisning oppe i venstre hjørne i spillvinduet vårt: 

![Bildebeskrivelse](./variabel-2.png)

# Steg 2: Programmer jordhaugene til å bli mindre når vi klikker på dem {.activity}
Vi starter med å programmere **Jordhaug 1** til å bli mindre når vi har klikket på den 5 ganger. 

- [ ] For at figuren skal reagere på at vi klikker på den, må vi først hente ut en hendelsesblokk som heter `Når denne figuren klikkes`{.blockevents}. Den finnes i menyen under `Hendelser`{.blockevents}. Dra kodeblokken ut i programmeringsfeltet. 
Deretter skal vi hente frem en `variabelblokk`{.blockdata} som skal hjelpe spillet vårt med å registrere hvor mange ganger vi klikker på jordhaugen, nemlig `endre (antall klikk) med 1`{.blockdata}.

![Bildebeskrivelse](./antall-klikk.png)

## Test prosjektet {.flag}
Test prosjektet! Hva skjer når du trykker på figuren Jordhaug 1 nå? Ser du at “Antall klikk”-telleren i venstre hjørnet går oppover?

# Steg 3: Få antall klikk tilbake til 0 {.activity}
{.activity}

- [ ] Hvis vi ikke legger til en egen kode som setter klikk-telleren vår tilbake til 0, blir det mye rot i tellingen! Vi finner frem en `hendelsesblokk`{.blockevents} som heter `Når (grønt flagg) klikkes`{.blockevents} og en variabelblokk som heter `sett antall klikk til 0`{.blockdata}.

![Bildebeskrivelse](./tilbake-til-null.png)


## Test! Klikk på jordhaugen og deretter klikk på grønt flagg - går antall klikk opp og så ned igjen til null? {.flag}

# Steg 4: Få jordhaugen til å registrere at vi har klikket på den 5 ganger {.activity}
- [ ] For at spillet vårt skal kunne reagere på antall klikk, må vi utvide koden vår med en `styringsblokk`{.blockevents}. Styringsblokker kan blant annet brukes til å tolke informasjon som variablene våre husker på for oss - som f.eks antall klikk. Vi henter derfor ut en `Hvis`{.blockevents}-blokk:

![Bildebeskrivelse](./hvis.png)

- [ ] Her ønsker vi at `styringsblokken`{.blockevents} skal hjelpe oss med å fortelle spillet at “Hvis `antall klikk`{.blockdata} er 5, så skal noe skje med figuren”. 
For at koden skal kunne sammenligne antall klikk med tallet 5, trenger vi også en `operatorblokk`{.blockoperators} som kan sammenligne antall klikk som `variabelen`{.blockdata} vår husker på for oss:

![Bildebeskrivelse](./operatorer.png)

- [ ] Denne klossen legger vi inni den spisse delen av Hvis-blokken i koden vår:

![Bildebeskrivelse](./hvis-pluss-operator.png)
 

- [ ] For å sammenligne antall klikk, henter vi ut den lille kodeblokken `Antall klikk`{.blockdata} fra `Variabler`{.blockdata}: 

 
![Bildebeskrivelse](./antall-klikks.png)

- [ ] Denne legger vi inni `operatorblokken`{.blockoperators}:

![Bildebeskrivelse](./hvis-operatorer.png)

Nå har vi laget en kode som sier at “*Når jeg klikker på denne figuren, skal huskelappen min huske ett ekstra klikk, og hvis antall klikk er lik 5, så skal noe skje*”.

# Steg 5: Få jordhaugen til å bli mindre etter 5 klikk {.activity}

Det neste steget er å få jordhaugen til å bli et hakk mindre etter 5 klikk. Det gjør vi ved å endre utseendet til figuren vår. Under `Utseende`{.blocklooks} i menyen finner du en blokk som heter `Endre størrelse med`{.blocklooks}. Denne skal vi bruke til å gjøre figuren mindre! 

- [ ] Vi putter derfor endre størrelse med -20 inn i koden vår. Når vi skriver inn -20, betyr det at figuren blir 20% mindre. 

![Bildebeskrivelse](./mindre-med-20.png)

# Steg 6: Få figuren til å bli mindre etter flere klikk! {.activity}

Målet med å grave i disse jordhaugene er at de skal bli mindre, og til slutt helt borte så vi kan se fossilene. Man må jobbe for å grave frem fossiler, derfor skal jordhaugene våre bli mindre minst tre ganger. 

- [ ] For å gjøre dette enkelt kan vi kopiere hele`Hvis-koden`{.blockcontrol} og lime den på nytt:

![Bildebeskrivelse](./kopier.png)

- [ ] For hver ny `Hvis-kode`{.blockevents} vi utvider koden med, øker vi `antall klikk`{.blockdata}:

![Bildebeskrivelse](./utvidet-kode.png)


## Test prosjektet {.flag}
Test hva som skjer når du nå trykker på jordhaugen mange ganger! Hva skjer? Blir den helt borte? 

# Steg 7:  Få jordhaugen til å bli helt borte!  {.activity}


- [ ] Til slutt ønsker vi jo at hele jordhaugen skal bli borte, så vi kan se fossilet! Derfor limer vi inn / utvider vi koden med en ekstra `Hvis`{.blockevents}-kode og finner frem `skjul`{.blocklooks}-blokken under `Utseende`{.blocklooks}. Denne blokken gjør slik at figuren vår blir usynlig! 

![Bildebeskrivelse](./helt-borte.png)

## Test spillet ditt! Hva skjer når du klikker på jordhaugen 20 ganger? Blir jordhaugen helt borte?  {.flag}

# Steg 8: Få jordhaugen tilbake, så du kan spille flere ganger! {.activity}

Slik spillet er kodet akkurat nå, kommer ikke jordhaugen tilbake - og da blir det et ganske kjedelig spill som kun kan spilles en gang. Derfor må vi få figuren tilbake igjen i full størrelse! 

- [ ] Vi finner to nye utseendeklosser til å legge til i`Når (grønt flagg) klikkes`{.blockevents}-koden vår: `vis`{.blocklooks} og `sett størrelse til 100%`{.blocklooks}:

![Bildebeskrivelse](./vis-kode.png)

## Test! Spill spillet på nytt, og klikk på grønt flagg når jordhaugen har blitt borte - dukker den opp igjen i full størrelse? {.flag}

# Steg 9: Lag en lyd når du finner fossilet {.activity}

For å markere at vi har funnet fossilet er det morsomt hvis det kommer en liten lyd! Kanskje en triumferende salutt, eller et dinosaurbrøl? Du bestemmer! 
- [ ] Vi finner `lydblokkene`{.blocksound} i menyen, og velger en `lyd`{.blocksound} som spilles av når jordhaugen `skjules`{.blocklooks}:
      
![Bildebeskrivelse](./lyd.png)

For å velge lyd, trykker vi oppe til venstre over menyen:

![Bildebeskrivelse](./lydbibliotek.png)

Her velger vi lyden “`Win`{.blocksound}”

# Steg 10: Kopier koden over til de andre jordhaugene og grav frem de fire andre fossilene! {.activity}
Siden dette er et enkelt spill, hvor kodene er like for alle figurene kan vi enkelt bare dra kodene over til de andre figurene for å automatisk lage kopier. 
- [ ] På dette skjermbildet ser du at vi drar koden over til figur-feltet og når figuren vi ønsker skal få samme kode får en **lilla kant rundt seg**, betyr det at vi kan slippe og koden kopieres automatisk:
      
![Bildebeskrivelse](./kopier-kode.png)

Nå har vi et ferdig fossilspill! 

## Utfordring {.challenge}

- [ ] Nå kan dere justere kodene deres helt selv - kanskje det skal bli supervanskelig å grave frem fossilene? At man må klikke flere hundre ganger for at jordhaugene skal bli mindre? 

- [ ] Kan du utvide koden så det lager lyd hver gang man “graver” (klikker på jordhaugfiguren)? 



## Lagre spillet {.save}

Vi har laget...

Husk å lagre spillet/programmet ditt. Når du er ferdig kan du klikke på "Legg
ut"-knappen. Da vil det bli lagt ut på Scratch-hjemmesiden din slik at du enkelt
kan dele det med familien og vennene dine.
