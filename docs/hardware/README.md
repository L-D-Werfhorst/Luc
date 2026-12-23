[Project](../../README.md) / Hardware

# Hardware en verbindingen

De Panel PC combineerde besturing en bediening. De nieuwe PLC voert de besturing uit en het aparte paneel toont de bestaande visualisatie. Deze opzet maakt het eenvoudiger om later schermen toe te voegen.

## Installatie

| Functie | Onderdeel | Wijziging of testresultaat |
|---|---|---|
| Besturing | B&R X20CP1686X | Vervangt de 5PPC2200_AL14_000. Project overgezet met Automation Studio 4.12 en Automation Runtime S4.93. |
| Bedieningspaneel | B&R 6PPT80.121E-10A | Bestaande VC4-visualisatie panel1 behouden. |
| CANopen-master | X20IF1041-1 | Oorspronkelijke master hergebruikt na een test met de X20IF1072. |
| Aandrijvingen | Lenze i550 | Communicatie als werkend gemeld op 17 december. Definitieve bussnelheid nog te documenteren. |
| I/O | X2X en POWERLINK | De groep van 8EI4X5HWT10.0700 t/m gantryrot is via POWERLINK gekoppeld. Overige losse modules zijn via X2X gekoppeld. |
| Recepten | USB-stick op IF4 | Van het scherm naar de PLC verplaatst. De receptenlijst werd zichtbaar. |
| Voeding | Instelbare beveiliging | De eerdere zekering van 0,5 A is vervangen. 1–8 A is het bereik van de vervanger. De gekozen instelling is onbekend. |

## Netwerktest van 4 december

De laptop was aangesloten op IF2. IF3 werd tijdelijk van POWERLINK naar Ethernet omgezet voor de schermtest. De PLC beantwoordde vier van vier pingverzoeken. De definitieve poortindeling is hiermee nog niet vastgesteld.

## FG-encoder van de vouwlijmmachine

Voorheen las de ACOPOS-regelaar de teller rechtstreeks via POWERLINK. Na verplaatsing van de encodermodule naar de X2X-bus neemt de PLC die taak over.

1. De PLC leest elke cyclus de tellerstand via X2X.
2. De PLC berekent de verplaatsing met 80 telstappen per millimeter.
3. De virtuele as `gVAxSeInBot` ontvangt de positie. De servo van de onderste invoerband volgt deze as.
4. Na een reset neemt de virtuele as de actuele positie over om een positiesprong te voorkomen.

De optie `EncoderViaPlc` staat standaard uit voor bestaande machines. Alarm 147 meldt een encoderfout of een opstarttijd van de as boven 20 seconden.

[Bron en tijdlijn](../../CHANGELOG.md) · [Open controles](../../TAKEN.md)
