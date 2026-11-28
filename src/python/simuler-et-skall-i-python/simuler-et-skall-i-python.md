---
title: Simuler et skall i Python!
author: Nora Jeanett Tønnessen
language: nb
---
![Bildebeskrivelse](./image-2.png)

# Simuler et skall i Python! {.intro}

![Bildebeskrivelse](./header-tegneoppgave.png)

# Hva skal vi gjøre?  {.activity}
Har du sett et sneglehus? Spiralen er ikke tilfeldig. Mange skall vokser etter enkle regler, og de reglene kan du programmere selv.

Ammonitter var blekkspruter med spiralskall som levde for millioner av år siden. Vi kjenner dem fra fossiler. Forskere bruker matematikk og kode til å simulere hvordan skallene vokste, og hvordan evolusjonen kan ha vært begrenset av det.

I denne oppgaven skal du bruke Python og Turtle Graphics til å tegne et skall som vokser. Du styrer en skilpadde med en penn, og skilpadden tegner det du ber den om.

**Hva skal du lære?**
- Å bruke variabler og løkker i Python
- Å eksperimentere med tall og se hva som endrer seg
- Å se hvordan enkle regler kan lage former fra naturen
  
**Du trenger**: En nettleser og siden pythonsandbox.com/turtle. Du trenger ikke installere noe -> [lenkebeskrivelse](https://pythonsandbox.com/turtle)

**Rapport**: Skriv svarene på spørsmålene i et eget dokument sammen med koden din og skjermbilder av figurene dine. Spørsmålene står i fet skrift.





#  Bakgrunn {.activity}

Vi simulerer skallet i 2D, ett veksttrinn om gangen. Skilpadden er ytterkanten av skallåpningen (aperturen). Når skallet vokser, flytter kanten seg utover. Det finnes tre regler:
1.     Gå en avstand: distance1.
2.     Sving et antall grader: rotationangle.
3.     Gjør neste steg litt lengre: gang distance1 med distancefactor.

![Bildebeskrivelse](./snegle-1.png)

Dette er enkle og rimelige antakelser, men modellen har ett alvorlig problem. Vi snakker om det i timen. Tenk gjerne over hva det kan være mens du jobber.

# Steg 1: Åpne siden og lag en skilpadde  {.activity}

Åpne pythonsandbox.com/turtle. Skriv koden i Editor Window (til venstre) og trykk ▶ for å kjøre. Tegningen kommer i Turtle Window (til høyre).

```python
import turtle
 
t1 = turtle.Turtle()
t1.speed(5)   # 1 = sakte, 10 = raskt
```
Linjer som starter med # er kommentarer. Python hopper over dem.

## Sjekk selv {.check}
- [ ] Jeg ser en liten pil i Turtle Window
- [ ] Jeg har prøvd knappen Animate og den røde stoppknappen


# Steg 2:Få skilpadden til å tegne {.activity}
Skilpadden kan to ting. forward(x) går x steg og tegner en strek. left(x) svinger x grader mot venstre. 90 grader er et rett hjørne, og 360 grader er en hel runde.

Legg til disse tre linjene under t1.speed(5)

```python
t1.forward(100)
t1.left(90)
t1.forward(100)
```


## Test selv {.flag}
Tegn en trekant. Tips: svingen i en likesidet trekant er 120 grader. 

Hva skjer hvis du svinger 45 grader i stedet for 90?


# Steg 3:  Gjenta med en løkke {.activity}
Du slipper å skrive samme linje mange ganger. for i in range(4) betyr «gjør dette 4 ganger». Linjene i løkka må rykkes inn med fire mellomrom.

Bytt ut de tre linjene fra steg 2 med en løkke som tegner et kvadrat:

```python
for i in range(4):
   t1.forward(100)
  t1.left(90)
```
range(4) sier noe om hvor mange ganger løkka gjentar seg.  


Prøv nå mange små steg med liten sving og endre antall ganger løkken skal gjenta seg: 

```python
for i in range(50):
   t1.forward(10)
  t1.left(7)
```

Mange små streker med litt sving blir en kurve. Slik lager vi skallet. 

## Test selv! {.check}
- [ ] Tegn trekanten på nytt, men med en løkke
- [ ] Figuren er nesten en sirkel, men ikke helt. Hvorfor? Tips: regn ut 50 x 7

# Steg 4: Gi tallene navn {.activity}

En variabel er en lapp med et navn som husker et tall. Da trenger du bare endre tallet ett sted.

Bytt ut løkka fra steg 3 med variabler og en løkke som bruker dem. Variablene står over løkka:

```python
distance1 = 0.2
rotationangle = 7
 
for i in range(250):
    t1.forward(distance1)
	t1.left(rotationangle)

```
Du får en bitteliten sirkel. Skallet vokser ikke ennå.

## Test selv {.check}
- [ ] Endre rotationangle til 10 og kjør igjen.
- [ ] Endre distance1 til 2. Hva skjer med størrelsen?


# Steg 5: La skallet vokse  {.activity}
Gang distance1 med distancefactor etter hvert steg. Verdien 1.02 betyr 2 % lengre for hvert steg. Før du går videre: sett distance1 tilbake til 0.2 og rotationangle tilbake til 7.

Legg til denne linjen under distance1 = 0.2:

```python
distancefactor = 1.02
```


Legg til denne linjen nederst i løkka, med samme innrykk som linjene over:

```python
	distance1 = distance1 * distancefactor
```

`Tips`Den nye linjen i løkka er ikke en ligning. Python regner ut høyre side først og legger svaret i variabelen. Det blir 0,2, så 0,204, så 0,208 og så videre.

## Sjekk selv: {.check}
- [ ] Jeg får en spiral med omtrent fem runder
- [ ] Strekene blir lengre og lengre

## Spørsmål: {.challenge}
Beskriv formen på skallet. Hva gjør at det blir en spiral og ikke en sirkel? 


# Steg 6: Utforsk veksten  {.activity}
Bytt ut tallet i distancefactor = 1.02 og kjør på nytt.  - Prøv 1.005, 1.01, 1.05, 1.1 og 1.2. 

Er verdien stor, bytt ut 250 i range(250) med færre steg, for eksempel 40. 

Sett begge tilbake til 1.02 og 250 når du er ferdig.

## Sjekk selv: {.check}
- [ ] Ta skjermbilde av minst tre ulike spiraler
- [ ] Skriv én setning om hver: tett eller åpen? Rask eller langsom vekst?

## Spørsmål 2: {.challenge}
Hvilke dyr med skall ligner på spiralene dine? Det trenger ikke være blekkspruter. Skriv minst to eksempler og hvilken distancefactor som passer.


# Steg 7: Gi skallet en indre kant  {.activity}
Åpningen har to kanter. Den indre vokser langsommere enn den ytre. innerscale = 0.2 betyr at den indre kanten tar 20 % så lange steg. Vi trenger en ny skilpadde, t2, som gjør det samme som t1, men med distance2.

Legg til disse to linjene under t1.speed(5):

```python
t2 = turtle.Turtle()
t2.speed(5)
```

Legg til disse to linjene under rotationangle = 7:

```python
innerscale = 0.2
distance2 = distance1 * innerscale
```

Legg til disse tre linjene nederst i løkka, med samme innrykk som linjene over:

```python
t2.forward(distance2)
    t2.left(rotationangle)
	distance2 = distance2 * distancefactor
```
`Tips` distance2 må settes før løkka, mens distance1 fortsatt er 0,2.
## Sjekk selv {.check}
- [ ] Jeg ser to spiraler som starter på samme sted
- [ ] Den ene er stor og den andre er mindre


# Steg 8: Fyll skallveggen  {.activity}
Tegn en strek mellom indre og ytre kant i hvert steg. Skilpadden t1 husker hvor den er, hopper til t2, tegner en strek og hopper tilbake.

Legg til disse tre linjene nederst i løkka, under linjene fra t2:

```python
OldPos = t1.pos()
    t1.goto(t2.pos())
	t1.goto(OldPos)
```

`Tips` Får du feil om at OldPos ikke finnes, sjekk at det er skrevet helt likt begge steder. Står du fast, finner du hele koden under Fasit.

## Sjekk selv  {.check}
- [ ] Skallet har kamre langs hele sprialen
- [ ] Programmet gir ingen feilmelding

# Steg 9:Utforsk innerscale  {.activity}
Hold distancefactor på 1.02. Prøv innerscale fra 0.1 til 0.6.

## Sjekk selv {.check}
- [ ] Ta skjermbilde av 0.1, 0.3 og 0.6
- [ ] Hvilken verdi gir mest plass i åpningen? Hvilken bruker minst skallmateriale?

## Spørsmål {.challenge}

Hvordan påvirker innerscale skallformen? Hva er bra og dårlig med de ulike formene for dyret? Tenk på plass, skallmateriale og beskyttelse.

# Steg 10: Eksta  {.activity}
 - Farger: t1.color('blue') og t2.color('red')
 - Tykkere strek: t1.pensize(2)
 - Skjul skilpaddene: t1.hideturtle() og t2.hideturtle()
 - Prøv rotationangle 5 eller 10. Kan du lage et skall som ligner noe du har sett i naturen?

# Steg 11: Skall som står rett opp  {.activity}

Forskere bruker også matematiske modeller til å studere hvordan dyrene levde og beveget seg. Noen blekkspruter hadde rette skall: Orthoceras, Endoceras og Baculites. De kalles ortokoner, og de tegnes ofte svømmende vannrett. Stemmer det? Vi undersøker ved å regne ut massesenteret og oppdriftssenteret.

**Massesenteret** er tyngdepunktet til gjenstanden.

**Oppdriftssenteret** er punktet der oppdriften virker.

Regelen: En gjenstand under vann dreier seg til massesenteret ligger rett under oppdriftssenteret. En flyter på et fiskesnøre er et eksempel.

Skallet er en lang kjegle. Den indre delen (fragmokonen) er fylt med gass. Den ytre delen (boligkammeret) inneholder bløtdelene. Vi gjør fire antakelser:

1. Det finnes ikke skallmateriale utenom den ytre kjeglen. Vi ser bort fra skilleveggene (septa), som er tynne, og fra sifunkelrøret og andre faste avleiringer i fragmokonen.
2.     Fragmokonen er helt fylt med gass, uten væske. Det er delvis urealistisk.
3.     Bløtdelene har samme tetthet som vann og utelates fra regnestykket.
4.     Boligkammeret utgjør 30 % av total skalllengde.

![Bildebeskrivelse](./skall-3.png)

## Test selv  {.check}
- [ ]   Tegn figuren i rapporten din
- [ ]   Merk av hvor du tror massesenteret og oppdriftssenteret ligger, før du regner


`Fasit kode`

```python
import turtle
 
t1 = turtle.Turtle()
t2 = turtle.Turtle()
t1.speed(5)
t2.speed(5)
 
distance1 = 0.2
distancefactor = 1.02
rotationangle = 7
 
innerscale = 0.2
distance2 = distance1 * innerscale
 
for i in range(250):
    t1.forward(distance1)
    t1.left(rotationangle)
    distance1 = distance1 * distancefactor
 
    t2.forward(distance2)
    t2.left(rotationangle)
    distance2 = distance2 * distancefactor
 
    OldPos = t1.pos()
    t1.goto(t2.pos())
    t1.goto(OldPos)

```
![Bildebeskrivelse](./skall-4-3.png)


## Går noe galt? {.tip}
- Ingenting dukker opp: trykk ▶ og sjekk at import turtle står øverst.
- ParseError: bad input eller IndentationError: innrykket mangler eller er ulikt. Trykk Tab foran linjene under for ...: slik at alle står like langt inn.
- Tegningen går utenfor vinduet: bruk færre steg, for eksempel range(150).
- Det går tregt: sett speed(10).
- Du ser ikke noe skall: sjekk at forward står inne i løkka og at distance1 ikke er 0.


