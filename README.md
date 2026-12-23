# RoboPacker_NewPLC

**LucPacker · Project C-tech** &nbsp; | &nbsp; Technisch projectdossier · 23 december 2026

De Robopacker is overgezet van een Panel PC naar een B&R X20CP1686X met een apart bedieningsscherm. Dit dossier beschrijft hoe de aandrijvingen, recepten en encoder zijn overgezet en wat de CPU-tests met dozen hebben opgeleverd.

## Stand van het project

| Onderdeel | Laatste controle |
|---|---|
| PLC en I/O | Alle modules gekoppeld. De laatste gemelde rebuild gaf 0 fouten. |
| Bediening | De receptenlijst is zichtbaar op panel1. De verbinding met VC4 vanuit ARsim blijft open. |
| Aandrijvingen | CANopen werkt volgens de testmelding. De definitieve bussnelheid ontbreekt nog in het verslag. |
| CPU | Vier rondes met meerdere dozen gaven gemiddeld **63%** en maximaal **69%**. Het doel van 60% gemiddeld is nog niet gehaald. |

![Gemiddelde CPU-belasting bij vier tests met dozen, van 65 naar 63 procent](docs/cpu/gemiddelde.svg)

[Bekijk de meetwaarden en pieken](docs/cpu/README.md) · [Open de takenlijst](TAKEN.md)

## Wegwijzer

| Document | Wat vind je er? |
|---|---|
| [Hardware en verbindingen](docs/hardware/README.md) | Oude en nieuwe besturing, modules, bussen en het signaalpad van de encoder |
| [CPU-optimalisatie](docs/cpu/README.md) | Testcondities, grafieken, Profiler-resultaten en codewijzigingen |
| [Storingen](docs/storingen/README.md) | Symptomen, uitgevoerde acties, resultaten en open vragen |
| [Taken en voortgang](TAKEN.md) | Afgeronde controles en wat nog nodig is om open taken af te sluiten |
| [Wijzigingslogboek](CHANGELOG.md) | Reconstructie per datum, inclusief tijdelijke tests en wijzigingen zonder bevestigde datum |

## Werkwijze

Leg een nieuwe wijziging eerst vast in het [logboek](CHANGELOG.md) met datum, oude en nieuwe situatie, reden en testresultaat. Werk vervolgens het bijbehorende overzicht en de takenlijst bij. Vermeld of de wijziging in een testkopie, in ARsim of op de machine is gecontroleerd.

Dit dossier bevat projectdocumentatie. De historische PLC-bronversies en een formeel vrijgaveverslag zijn hier niet beschikbaar.
