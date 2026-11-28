---
title: Simulering av økosystem med rovdyr og byttedyr
author: Nora Jeanett Tønnessen
language: nb
---


# Simulering av økosystem med rovdyr og byttedyr  {.intro}

![Bildebeskrivelse](./hare-1.png)

I naturen lever rovdyr og byttedyr sammen i økosystemer der de er avhengige av hverandre. Rovdyr trenger byttedyr for å få mat, mens antallet rovdyr påvirker hvor mange byttedyr som overlever. 
Men hva skjer hvis det plutselig blir for mange rovdyr? Eller hvis det blir så få byttedyr at rovdyrene ikke får nok mat? 

Ved hjelp av matematikk og programmering kan vi lage simuleringer som beregner hvordan antallet dyr i et økosystem kan endre seg over tid.

I denne oppgaven skal vi bruke Python til å simulere et økosystem med rever og kaniner! Vi skal lage en graf som viser hvordan bestandene utvikler seg, og eksperimentere med ulike tall for å se hvordan endringer påvirker balansen i naturen. 

**Vi skal se på:**
- hvor raskt kaninene formerer seg
- hvor mange kaniner revene spiser
- hvor raskt revebestenden minker uten nok mat
- hvor mye tilgangen på kaniner bidrar til revebestandens vekst
- antall rever ved simuleringens start
- antall kaniner ved simuleringens start

**Du trenger** En python-editor som har Matplotlib. eksempel: [lenkebeskrivelse](https://colab.research.google.com/)



# Bakgrunn {.activity}

Antallet dyr av en art i et område kaller vi en bestand. Mange kaniner gir revene god mat, så revebestanden vokser. Men flere rever spiser flere kaniner. Til slutt blir det for få kaniner, og revene begynner å minke. Da får kaninene vokse igjen, og mønsteret gjentar seg.

Vi lager en matematisk modell, en forenklet utgave av virkeligheten. Den har fire faktorer:

- a = 0.10: kaninene får 10 % flere unger hver uke
- b = 0.005: hvor stor andel av kaninene hver rev spiser per uke
- c = 0.04: hvor mange rever som dør per rev hver uke
- d = 0.0004: hvor mye tilgangen på kaniner bidrar til at revebestanden vokser

Vi starter med 100 kaniner og 15 rever. Tallene er eksempelverdier i en forenklet modell, og er ikke målt på ekte rever og kaniner.

# Steg 1: Importer Matplotlib {.activity}

Et bibliotek er en samling ferdigskrevet kode du kan bruke. Matplotlib lager grafer. Vi gir det kortnavnet plt, så vi slipper å skrive hele navnet hver gang.

Skriv dette øverst i programmet: 

```python
import matplotlib.pyplot as plt
```

## Sjekk selv  {.check}

- [ ] Jeg kan kjøre programmet uten feilmelding

`Går det galt? ` Får du ModuleNotFoundError, har ikke editoren din Matplotlib. Spør læreren.

## Tips i kodeditoren{.tip}

Trykk på play ved siden av koden du har skrevet for at den skal kjøre.  Skal se slik ut når første steg er ferdig: 
![Bildebeskrivelse](./oko-6.png)

Når du får en grønn check på venstre side som vist på bilde, er du klar for neste steg. 
![Bildebeskrivelse](./okosystem-1.png)

For å legge til en nye kode-blokk, så må du hovre over med musen på midten og så trykke +code: 
![Bildebeskrivelse](./oko-5.png)


# Steg 2: Lag variabler  {.activity}

Hver faktor i modellen blir en variabel. Vi trenger også antall rever og kaniner ved satrt. 

Legg til disse linjene under import-linjen i et nytt kode felt. 

```python
a = 0.10
b = 0.005
c = 0.04
d = 0.0004
 
rever = 15
kaniner = 100
```

## Sjekkliste {.check}

- [ ] Hva betyr a = 0.10? Tips: hva skjer med kaninene hvis ingen blir spist?


## I kodeeditor  {.tip}
Skal se slik ut når du er ferdig med steg 2: 
![Bildebeskrivelse](./oko-2.png)

# Steg 3: Lag lister {.activity}
Vi vil lagre antall dyr for hver eneste uke, slik at vi kan tegne en graf. Det gjør vi med lister. En liste kan holde mange tall, ikke bare ett.

Legg til disse to linjene under variablene:

```python
reveliste = []
kaninliste = []
```

Listene er tomme nå. Vi fyller dem underveis i simuleringen.

# Steg 4: Lag en løkke {.activity}
Vi simulerer 200 uker, nesten fire år. for t in range(200) gjentar koden under 200 ganger. Hver runde er én uke. append() legger et nytt tall på slutten av en liste.

Legg til dette under listene i nytt kode felt. Trykk Tab foran linjene under for-linja:

```python
for t in range(200):
    kaninliste.append(kaniner)
    reveliste.append(rever)
```


## Sjekk selv:  {.check}
- [ ] De to linjene under står like langt inn
- [ ] Programmet kjører uten feilmeldinger

## HUSK: For de neste oppgavene {.tip}
For hver gang du legger til noe i løkken du lagde i steg 4, må dere trykke på play-kanppen på venstre side av kodefeltet.

# Steg 5: Regn ut kaninene  for neste uke {.activity}
To ting påvirker kaninene. Nye kaniner blir født, og noen blir spist.
- a * kaniner er nye kaniner. 100 kaniner × 0.10 gir 10 nye.
- b * kaniner * rever er kaniner som blir spist. Flere rever gir flere spist.

Legg til denne linjen nederst i løkka, nå i **SAMME** kode felt, med samme innrykk som linjene over:

```python
	kaniner_neste = kaniner + (a * kaniner) - (b * kaniner * rever)
```
## Test selv  {.check}
- [ ] Regn ut for hånd med 100 kaniner og 15 rever. Tips: 100 + 10 minus kaninene som blir spist.

Se fasit nederst i oppgaven. 

# Steg 6: Regn ut revene for neste uke {.activity}
Også her er det to ting. Rever dør, og god tilgang på kaniner gjør at det blir flere rever.
- c * rever er revene som dør.
- d * kaniner * rever er veksten, som avhenger av både rever og kaniner.
  
Legg til en linje under kaninutregningen, i løkka. Lag selv variabelen rever_neste.

`Tips`: Start med antall rever du har, trekk fra de som dør, og legg til veksten.

# Steg 7: Oppdater bestandene {.activity}
Før løkka går en ny runde, må kaniner og rever få de nye tallene. Vi regner ut begge før vi oppdaterer, slik at de to utregningene bygger på samme uke.

Legg til disse to linjene nederst i løkka:

```python
kaniner = kaniner_neste
rever = rever_neste
```
Hele løkka skal nå se slik ut :

```python
for t in range(200):
    kaninliste.append(kaniner)
    reveliste.append(rever)
    kaniner_neste = kaniner + (a * kaniner) - (b * kaniner * rever)
    rever_neste = rever - (c * rever) + (d * kaniner * rever)
	kaniner = kaniner_neste
	rever = rever_neste

```


## Sjekk selv: {.check}
- [ ] Alle linjene i løkka står like langt inn
- [ ] Hver liste får 200 tall når løkka er ferdig

# Steg 8: Lag en graf  {.activity}
Nå tegner vi grafen. Dette skal stå utenfor løkka, helt nederst uten innrykk. Vi vil bare tegne grafen én gang, etter at alle utregningene er ferdige.

Legg til nederst i programmet i en ny kode blokk, uten innrykk:

```python
plt.figure(figsize=(10, 5))
plt.plot(kaninliste, color='blue')
plt.plot(reveliste, color='red')
plt.show()
```

## Test selv: {.check}
- [ ] Kjør programmet. Jeg ser to linjer, en blå og en rød
- [ ] Bytt farge på revelinja og kjør igjen
- [ ] Hvordan utvikler kaninene og revene seg? Hva skjer med revene når kaninene blir færre?


# Steg 9: Gjør grafen lettere å lese  {.activity}
Andre må kunne forstå grafen din. Legg til navn på linjene, en overskrift og aksetitler.

Bytt ut de to plt.plot-linjene med disse:

```python
plt.plot(kaninliste, color='blue', label='Kaniner')
plt.plot(reveliste, color='red', label='Rever')
```

Legg til disse linjene rett over plt.show():

```python
plt.title('Utvikling i reve- og kaninbestanden')
plt.xlabel('Antall uker')
plt.ylabel('Bestandsstørrelse')
plt.legend()
plt.grid()
```

## Sjekk selv:  {.check}
- [ ] Grafen har overskrift og tekst på begge aksene
- [ ] Jeg ser en forklaring på hva blå og rød linje betyr


## Eksperimenter {.challenge}
**Endre bare én ting om gangen. Gjett hva som skjer før du kjører. Sett tallene tilbake til de opprinnelige mellom hvert forsøk.**

**1.  En god vår for kaninene
Kaninene får mye mat og flere unger. Bytt ut a = 0.10 med a = 0.15.**

Test selv:
- [ ] Hva skjer med kaninene? Hva skjer med revene etterpå?
 
**2. Flere rever i området --> 
Bytt ut rever = 15 med rever = 30.**


Test selv:
- [ ] Hva skjer med kaninene? Er det alltid bra for revene å være mange?
 
**3. Sykdom rammer revene
Bytt ut c = 0.04 med c = 0.08.**

Test selv:
- [ ] Hvordan påvirker det begge bestandene?
 
**4. Finn balansen
Klarer du å finne tall der begge bestandene holder seg stabile hele tiden? Du kan endre startverdiene og a, b, c og d.**

Test selv:
- [ ] Jeg fant en balanse, og skrev ned tallene mine
 
`Hint:` Les bare hvis du står fast. Prøv rever = 20 og kaniner = 100.

**5. Hva mangler i modellen?
Virkeligheten er mer komplisert enn modellen vår. Tenk over hvordan disse kunne påvirket økosystemet:**
- Hvor mye mat kaninene har
- Årstider og temperatur
- Sykdommer
- Andre rovdyr og byttedyr
- Menneskelig aktivitet

 `Hvordan kunne du tatt hensyn til noen av disse i programmet ditt?`

# Fasit: REVE UTREGNING {.intro}

```python
rever_neste = rever - (c * rever) + (d * kaniner * rever)
```

## Ikke gå lengre ned hvis du ikke vil ha fasit på hele oppgaven!{.tip}


# Fasit: HELE KODEN  {.intro}

```python
import matplotlib.pyplot as plt
 
# Faktorer som påvirker bestandene
a = 0.10     # Kaninenes formeringsrate per uke
b = 0.005    # Andel kaniner spist per rev per uke
c = 0.04     # Revenes dødelighetsrate per uke
d = 0.0004   # Hvor mye kaniner bidrar til revebestandens vekst
 
# Antall dyr ved start
rever = 15
kaniner = 100
 
# Lister som lagrer utviklingen
reveliste = []
kaninliste = []
 
# Simuler 200 uker
for t in range(200):
    kaninliste.append(kaniner)
    reveliste.append(rever)
 
    kaniner_neste = kaniner + (a * kaniner) - (b * kaniner * rever)
    rever_neste = rever - (c * rever) + (d * kaniner * rever)
 
	kaniner = kaniner_neste
	rever = rever_neste
 
# Lag grafen
plt.figure(figsize=(10, 5))
plt.plot(kaninliste, color='blue', label='Kaniner')
plt.plot(reveliste, color='red', label='Rever')
plt.title('Utvikling i reve- og kaninbestanden')
plt.xlabel('Antall uker')
plt.ylabel('Bestandsstørrelse')
plt.legend()
plt.grid()
plt.show()


```

## Går noe galt?  {.tip}

- ModuleNotFoundError: editoren har ikke Matplotlib. Spør læreren.
- IndentationError: linjene i løkka må stå like langt inn. Trykk Tab foran hver av dem.
- NameError: en variabel er brukt før den er laget. Sjekk at variablene står over løkka.
- Ingen graf: sjekk at plt.show() står nederst, uten innrykk.
- Grafen er helt flat eller rar: sjekk at tallene i variablene er som i oppgaven.

## Lagre spillet {.save}

Vi har laget...

Husk å lagre spillet/programmet ditt. Når du er ferdig kan du klikke på "Legg
ut"-knappen. Da vil det bli lagt ut på Scratch-hjemmesiden din slik at du enkelt
kan dele det med familien og vennene dine.