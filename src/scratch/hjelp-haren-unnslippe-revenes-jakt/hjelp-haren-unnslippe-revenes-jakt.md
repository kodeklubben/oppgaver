---
title: Hjelp haren unnslippe revenes jakt
author: Nora Jeanett Tønnessen
language: nb
---

# Introduksjon {.intro}

![En rev jager en hare](./hare-1.png)

I naturen er det en balanse mellom rovdyr og byttedyr, der alle spiller hver sin rolle. Haren lever av plantebasert kost, mens reven er avhengig av å jakte på andre dyr for å overleve. At reven jakter på haren er derfor en naturlig del av naturens gang.

Gjennom millioner av år har rovdyrene og byttedyrene utviklet egenskaper som hjelper dem å overleve. Reven har en svært god luktesans og hørsel, og er flink til å snike seg inn på byttet sitt. Mens haren har lange, kraftige bakben som hjelper den med å løpe raskt og hoppe høyt, og god hørsel som oppdager farer langt unna.

I dette spillet skal du likevel prøve å hjelpe en hare unngå et møte med noen sultne rever! Hvor lenge klarer du å holde haren unna revene?

**Når du koder dette spillet skal du lære:**

- Å bruke koordinatsystemet for å plassere figurer
- Å bruke løkker til å gjenta handlinger
- Å animere figurer med draktbytter
- Å lage variabler for å lagre og endre informasjon
- Å simulere tyngdekraft og bevegelse i hopp
- Å bruke tilfeldige tall for å gjøre et spill mer uforutsigbart
- Å sende og motta meldinger mellom figurer i spillet
- Å programmere figurer til å reagere når de kolliderer med hverandre

# Steg 1: Åpne prosjektet {.activity}

Vi har laget et prosjekt du skal remikse for å lage spillet. Prosjektet inneholder bakgrunnen og figurene i spillet.

- [ ] Åpne **[grafikkprosjektet](https://scratch.mit.edu/projects/1444858581/)**.
- [ ] Dersom du ikke har en Scratchbruker eller ikke er logget inn trykker du **Se inni**. Dersom du er logget inn kan du trykke **Remiks**.

Du har nå et prosjekt med litt enkel hare-og-rev grafikk. Din jobb er å lage et spill!

# Steg 2: Få haren til å løpe  {.activity}

For at spillet skal se realistisk ut, skal du bruke draktene til haren til å animere en løpebevegelse. Trykk **Drakter** øverst til venstre. Her vil du se at haren har to forskjellige drakter.

## Animer haren {.check}

Gå tilbake til **Kode**-fanen. Du skal nå lage kode, bruk fargene på kodeklossene for å raskt finne dem.

- [ ] Start med `Når @greenflag klikkes`{.b}. Dra den til kodeområdet. Denne vil kjøre når du starter spillet.
- [ ] Du skal først få haren til å løpe på stedet. Dra ut en `gjenta for alltid`{.blockcontrol}-kloss og pusle den sammen med den første klossen.
- [ ] Legg en `neste drakt`{.b}-kloss inn i denne

Koden din skal nå se slik ut:

```blocks
når @greenFlag klikkes
gjenta for alltid
    neste drakt
slutt
```

## Test prosjektet {.flag}

__Klikk på det grønne flagget.__ Hva skjer?

Nå beveger haren seg, men veldig raskt!

## Bedre animasjon {.check}

- [ ] For å fikse hastigheten kan du legge inn en kort pause mellom hvert draktbytte med en `vent () sekunder`{.b}-kloss.
- [ ] Prøv litt forskjellige tall for å se hvilken animasjon du liker best.

I eksempelet her brukes 0.3 sekunder. Koden ser nå slik ut:

```blocks
når @greenFlag klikkes
gjenta for alltid
    neste drakt
    vent (0.3) sekunder
slutt
```

# Steg 3: Plassér haren på bakken  {.activity}

For at det skal se ut som at haren løper på bakken skal du bruke koordinatsystemet i Scratch for å plassere haren når spillet starter. I koordinatsystemet sier `x`{.blockmotion} hvor figuren er i høyre-venstre-retning mens `y`{.blockmotion} kontrollerer opp og ned på skjermen.

## Sjekkliste {.check}

- [ ] Hent en ny `når @greenflag klikkes`{.b}-kloss. Legg den ved siden av koden du allerede har.
- [ ] Bestem posisjonen til haren ved å legge til `gå til x: () y: ()`{.b}.
- [ ] Bruk verdiene `-130` for `x`{.blockmotion} og `-100` for `y`{.blockmotion} for å plassere haren nede til venstre på skjermen.

```blocks
når @greenFlag klikkes
gå til x: (-130) y: (-100)
```

## Test prosjektet {.flag}

__Klikk på det grønne flagget.__ Hvor er haren? Test gjerne med andre tall til du skjønner hvordan de virker.

# Steg 4: Legg til tyngdekraft  {.activity}

Om du reiser deg opp og hopper vil tyngdekraften gjøre at du faller ned på bakken igjen. Figurene i Scratch blir ikke påvirket av tyngdekraft, så du må programmere en simulering av tyngdekraften.

## Lag en variabel {.check}

For å simulere tyngdekraften skal du bruke en `variabel`{.blockdata}. Du kan bruke variabler for å huske verdier underveis i spillet ditt.

- [ ] Gå til `variabel`{.blockdata}-kategorien og lag en ny variabel. Kall den `(hoppfart)`{.b}. Denne vil styre hvordan haren hopper opp og ned.
- [ ] Legg merke til at en ny boks med navnet `hoppfart` dukket opp i spillet. Du kan ta den bort ved å velge den bort i variabellisten.
- [ ] Legg inn `sett [hoppfart v] til (0)`{.b} nederst i koden fra forrige steg.

```blocks
når @greenFlag klikkes
gå til x: (-130) y: (-100)
sett [hoppfart v] til (0)
```

## Fall mot bakken {.check}

Tyngdekraften påvirker haren gjennom hele spillet. Du skal nå bruke `gjenta for alltid`{.blockcontrol} for å programmere dette:

- [ ] Legg `gjenta for alltid`{.blockcontrol} nederst i koden din.
- [ ] Du vil nå endre `y`{.blockmotion}-posisjonen til haren med `hoppfart`. Legg til `endre y med ()`{.b}.
- [ ] Hent `(hoppfart)`{.b} i variabelmenyen. Legg denne inni den hvite bobla i `endre`{.blockmotion}-klossen.
- [ ] Tyngdekraften trekker haren nedover. Du koder dette ved å gjøre `hoppfart` stadig mindre. Legg `endre [hoppfart v] med (-1)`{.b} nederst i løkka di.

```blocks
når @greenFlag klikkes
gå til x: (-130) y: (-100)
sett [hoppfart v] til (0)
gjenta for alltid
    endre y med (hoppfart)
    endre [hoppfart v] med (-1)
slutt
```

Hver gang koden inni blokken gjentar seg, vil verdien i `(hoppfart)`{.b} reduseres med 1. Etterhvert vil farten bli et minustall.

For eksempel, hvis haren har `(hoppfart)`{.b} `2` vil den neste runde ha `1`, så `0`, så `-1`, og så videre.

## Test prosjektet {.flag}

__Klikk på det grønne flagget.__ Hva skjer?

Du simulerer nå tyngdekraften! Haren faller nedover! Men, ser du et problem?

# Steg 5: Haren lander på bakken når den faller {.activity}

Haren faller helt til bunnen av skjermen. Tidligere i koden bestemte du at bakken er på `y`{.blockmotion} lik `-100`. Du skal nå bruke det samme tallet for å passe på at haren lander trygt på bakken.

## Sjekk om haren er på bakken {.check}

Du skal nå sjekke om haren er lavere enn `-100`, slik at du kan passe på at den ikke ramler under bakken. Til dette skal du bruke en `hvis`{.blockcontrol}-styringskloss.

- [ ] Hent ut `hvis`{.blockcontrol} fra styringskategorien. Legg den **ved siden av** resten av koden din inntil videre.
- [ ] Du skal sammenligne to verdier, finn derfor `() < ()`{.b} og legg den i det hvite feltet i `hvis`{.blockcontrol}-klossen.
- [ ] Hent `(y-posisjon)`{.b} fra bevegelsekategorien. Legg den i den første hvite bobla.
- [ ] Skriv `-100` i den andre hvite bobla.

```blocks
hvis <(y-posisjon) < (-100)>
slutt
```

Du har nå kodet et **vilkår**. Når koden din kjører sjekker den hele tiden om `y`{.blockmotion} er mindre enn `-100`, det vil si om haren er under bakken. Hvis den er det vil du sette haren tilbake på bakken.

- [ ] Legg `sett y til (-100)`{.b} inne i `hvis`{.blockcontrol}-klossen
- [ ] _Skru av_ tyngdekraften med `sett [hoppfart v] til (0)`{.b}.
- [ ] Flytt hele `hvis`{.blockcontrol}-klossen, med innhold inn i `gjenta for alltid`{.blockcontrol}-løkka du laget tidligere.

Nå vil koden se slik ut:

```blocks
når @greenFlag klikkes
gå til x: (-130) y: (-100)
sett [hoppfart v] til (0)
gjenta for alltid
    endre y med (hoppfart)
    endre [hoppfart v] med (-1)
    hvis <(y-posisjon) < (-100)>
        sett y til (-100)
        sett [hoppfart v] til (0)
    slutt
slutt
```

# Steg 6: Haren hopper {.activity}

Du er klar til å begynne med selve spillet. Haren skal hoppe når du trykker på mellomrom.

## Hopp med mellomrom {.check}

Du vil at haren hopper når du trykker mellomrom:

- [ ] Legg til en `når [mellomrom v] trykkes`{.b}-kloss. Denne starter en ny kode.
- [ ] Når du trykker mellomrom vil du sette en `hoppfart` slik at haren hopper. Pusle inn `sett [hoppfart v] til ()`{.b}
- [ ] Prøv med forskjellige tall til du finner en fin hoppehøyde. Et bra utgangspunkt er `14`.

```blocks
når [mellomrom v] trykkes
sett [hoppfart v] til (14)
```

## Test koden din {.flag}

__Klikk på det grønne flagget.__ Hva skjer når du trykker på mellomrom? Prøv å trykk flere ganger.

# Steg 7: Reven kommer {.activity}

Nå som haren kan løpe og hoppe, skal du programmere revene!

Revene løper fra høyre side av skjermen, mot haren til venstre. Etter at den har krysset skjermen dukker den opp igjen på høyre side.

## Programmer reven {.check}

- [ ] Trykk på **Rev 1**-figuren. Hver figur har sin egen kode, nå skal du programmere reven.
- [ ] Reven skal starte å løpe når du starter spillet. På samme måte som tidligere henter du en `når @greenflag klikkes`{.b}-kloss.
- [ ] Reven skal alltid løpe. Legg derfor til en `gjenta for alltid`{.blockcontrol}-løkke.
- [ ] Skjul reven før den begynner å løpe. Legg til `skjul`{.b} øverst i løkka.
- [ ] Koordinatene for `x`{.blockmotion} går fra `-240` til `240`. La reven starte litt utenfor skjermen med `gå til x: (300) y: (-100)`{.b}.

Koden din ser nå slik ut:

```blocks
når @greenFlag klikkes
gjenta for alltid
    skjul
    gå til x: (300) y: (-100)
slutt
```

Nå kan du vise reven og la den springe over skjermen:

- [ ] Legg til `vis`{.b} nederst i løkka.
- [ ] Avslutt løkka med `gli () sekunder til x: () y: ()`{.b}. Denne gjør at reven flytter seg over skjermen. Bruk `x`{.blockmotion} lik `-300` og `y`{.blockmotion} lik `-100`.
- [ ] Prøv litt forskjellige tall for sekunder. Hva gjør disse tallene? Dette eksempelet bruker `2` sekunder.

```blocks
når @greenFlag klikkes
gjenta for alltid
    skjul
    gå til x: (300) y: (-100)
    vis
    gli (2) sekunder til x: (-300) y: (-100)
slutt
```

Du kan også legge til ny kode som animerer reven på samme måte som haren:

```blocks
når @greenFlag klikkes
gjenta for alltid
    neste drakt
    vent (0.3) sekunder
slutt
```

Sjekk **Drakter** fanen og endre gjerne litt på utseendet til reven om du vil.

## Test selv! {.flag}

__Klikk på det grønne flagget.__ Løper reven over skjermen mot haren? Hopper haren når du trykker på mellomrom? Hva skjer hvis haren treffer reven?

# Steg 8: Avslutt spillet om reven fanger haren {.activity}

Akkurat nå skjer det ingen ting om reven fanger haren. Men spillet burde være over om haren ikke klarer å komme seg unna.

## Sjekk om reven berører haren {.check}

Du skal bruke noe som heter **kollisjonsdeteksjon**. Dette er kode som sjekker om to figurer berører hverandre. Om reven tar haren kan du stoppe hele spillet.

- [ ] Legg en ny `når @greenflag klikkes`{.b}-kloss på reven, ved siden av koden du allerede har skrevet.
- [ ] Plukk ut `vent til <>`{.b} og legg den under det nye flagget.
- [ ] Du må bestemme hva koden skal vente på. Finn `<berører [musepeker v]>`{.b} i `sansing`{.blocksense}-kategorien. Legg denne inn i `vent til`{.blockcontrol}-klossen.
- [ ] Bytt `musepeker` til `hare` på den siste klossen.
- [ ] Legg til `stopp [alle v]`{.b} nederst. Denne gjør at spillet ditt slutter.

Koden din vil nå se slik ut:

```blocks
når @greenflag klikkes
vent til <berører [hare v]>
stopp [alle v]
```

## Test Selv! {.flag}

__Klikk på det grønne flagget.__ Hva skjer når haren kolliderer med en rev? Avsluttes spillet? Slutter figurene å bevege seg?

# Steg 9: Avslutt med GAME OVER {.activity}

Du har også en _GAME OVER_-tekstfigur. Nå skal du få denne til å dukke opp når spillet avsluttes.

## Legg GAME OVER midt på skjermen {.check}

Du skjuler _GAME OVER_ først, for bare å vise den når reven fanger haren. For å gjøre dette skal du bruke en **melding**. Meldinger gjør at spillfigurene dine kan samarbeide.

- [ ] Velg **Game Over**-figuren.
- [ ] Start med `når @greenflag klikkes`{.b}
- [ ] Legg til `skjul`{.b} for at teksten skjules når spillet begynner.
- [ ] Bruk `gå til x: (0) y: (0)`{.b} for å plassere figuren midt på skjermen.

```blocks
når @greenflag klikkes
skjul
gå til x: (0) y: (0)
```

## Vis GAME OVER når spillet er slutt. {.check}

Reven vet når den har fanget haren, men det gjør ikke _GAME OVER_-teksten. Derfor må reven sende en melding til _GAME OVER_.

- [ ] Velg **Rev 1**-figuren og finn `vent til`{.blockcontrol}-koden.
- [ ] Legg inn `send melding (melding1 v)`{.b} rett før `stopp [alle v]`{.b}.
- [ ] Trykk på `melding1` og velg `Ny melding`. Kall meldingen `fanget hare`

```blocks
når @greenflag klikkes
vent til <berører [hare v]>
send melding (fanget hare v)
stopp [alle v]
```

Til slutt kan du velge **Game Over**-figuren igjen.

- [ ] Lag en ny kodeblokk som starter med `når jeg mottar [fanget hare v]`{.b}
- [ ] Du trenger bare å legge til en kloss til: `vis`{.b}

Den siste koden ser da slik ut:

```blocks
når jeg mottar [fanget hare v]
vis
```

## Test selv! {.flag}

__Klikk på det grønne flagget.__ Hva skjer om reven tar haren? Dukker _GAME OVER_ opp på skjermen?

## Flere ideer {.challenge}

Du har nå et ferdig spill! Men det er fortsatt mye spennende du kan gjøre for å videreutvikle spillet ditt! Her er noen ideer:

- Om du trykker mange ganger på mellomrom kan haren fly. Spillet blir mer realistisk om du begrenser hvordan mellomrom-knappen virker.
- Hva med flere rever? Du kan lage spillet vanskeligere om det er flere revefigurer å hoppe over.
- Kanskje noen rever springer saktere og noen raskere?
- Legg til poeng! Ett poeng for hver rev haren hopper over.
- Hva om haren også kan bevege seg sidelengs? Du kan bruke piltastene for å gå til høyre eller venstre.
- Kanskje det også er ørner i skogen? Du kan lage ørner som flyr over haren og gjør det vanskeligere å hoppe.

Prøv noen av disse ideene! Eller kanskje du har noe annet du vil teste? Under finner du noen detaljer om hvordan du kan kode noe av dette.

# Steg 10: Dobbelhopp {.activity}

Om du holder inne mellomromstasten flyr haren din over alle revene. Det føles som juks! Du skal nå legge til en variabel som teller når haren hopper.

## Tell hopp {.check}

Velg **Hare**-figuren. Du skal gjøre flere små endringer i koden din.

- [ ] Lag en ny `variabel`{.blockdata}. Kall den `antall hopp`. Denne skal telle hvor mange hopp haren har gjort siden sist den var på bakken.
- [ ] Legg `sett [antall hopp v] til (0)`{.b}-klosser rett under begge stedene du har `sett [hoppfart v] til (0)`{.b}.
    - Den første klossen setter `antall hopp` til `0` når spillet begynner.
    - Den andre setter `antall hopp` til `0` hver gang haren lander på bakken.
- [ ] Hent en `hvis`{.blockcontrol}-kloss og legg den øverst i koden som kjøres `når mellomrom trykkes`{.blockevents}. Klossen `sett [hoppfart v] til (14)`{.b} skal ligge inne i `hvis`{.blockcontrol}-testen.
- [ ] Legg inn `<(antall hopp) < (2)>`{.b} som et vilkar i `hvis`{.blockcontrol}-testen.
- [ ] Til slutt legger du til `endre [antall hopp v] med (1)`{.b} inne i testen.

Sluttresultatet ser slik ut:

```blocks
når [mellomrom v] trykkes
hvis <(antall hopp) < (2)>
    sett [hoppfart v] til (14)
    endre [antall hopp v] med (1)
slutt
```

To-tallet i `<(antall hopp) < (2)>`{.b} er viktig. Det sier at haren får lov til å gjøre dobbelhopp. Du kan trykke på mellomromtasten to ganger om du vil at haren skal hoppe ekstra høyt.

## Test Spillet ditt! {.flag}

__Klikk på det grønne flagget.__ Trykk to ganger raskt på mellomrom. Hopper haren dobbelt? Hva skjer hvis du endrer tallet `2` til `3`?

# Steg 11: Legg til en ekstra rev! {.activity}

For at spillet skal bli litt vanskeligere kan du kode en ekstra rev.

## Kopier reven {.check}

For å spare tid, kan du kopiere koden du allerede har skrevet for reven.

- [ ] Høyreklikk på **Rev 1** under spillet ditt. Velg **lag en kopi**.
- [ ] Velg den nye **Rev 2** figuren. Legg merke til at den har fått samme kode som **Rev 1**.

Trykk på det grønne flagget for å teste. Det er to rever, men de løper oppå hverandre. Du kan legge inn en liten pause eller la revene løpe i forskjellig hastighet:

- [ ] Legg inn `skjul`{.b} og `vent (1) sekunder`{.b} på **Rev 2**. Gjør dette over `gjenta for alltid`{.blockcontrol}-løkka som lar reven `gli`{.blockmotion} over skjermen.
- [ ] Du kan også endre hastigheten ved å bytte `2` til `2.5` i `gli (2.5) sekunder til x: (-300) y: (-100)`{.b}.

## Test selv! {.flag}

__Klikk på det grønne flagget.__ Har du to rever? Springer de i forskjellig hastighet? Lek litt med de forskjellige tallene til du har et spill du synes er passe vanskelig.

# Steg 12: Tilfeldige rever {.activity}

Tilfeldige tall kan du nesten alltid bruke til å gjøre spillet ditt mer interessant. Et tilfeldig tall fungerer nesten som når du slår en terning. Du vet ikke akkurat hva resultatet vil bli.

## Bruk tilfeldig hastighet {.check}

Du kan bruke `tilfeldig tall fra () til ()`{.b} i både `vent`{.blockcontrol}- og `gli`{.blockmotion}-klosser. Gjør dette på både **Rev 1** og **Rev 2**:

- [ ] Legg en ny `vent (tilfeldig tall fra (1.5) til (3.5)) sekunder`{.b} før `vis`{.b} klossen.
- [ ] Endre `gli`{.blockmotion}-klossen så den også bruker tilfeldighet: `gli (tilfeldig tall fra (1) til (3)) sekunder til x: (-300) y: (-100)`{.b}

Revene vil nå springe med ulik hastighet over skjermen.

## Lagre spillet {.save}

Du har laget et ferdig spill hvor du hjelper haren å komme seg unna revene.

Husk å lagre spillet/programmet ditt. Når du er ferdig kan du klikke på "Legg ut"-knappen. Da vil det bli lagt ut på Scratch-hjemmesiden din slik at du kan dele det med familien og vennene dine.
