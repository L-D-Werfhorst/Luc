[Project](../../README.md) / CPU-optimalisatie

# CPU-belasting van de Robopacker

De laatste vier rondes met meerdere dozen leverden **63% gemiddeld** en **69% maximaal** op. Voor het doel van 60% gemiddeld resteert 3 procentpunt.

## Tests met dozen op 17 december 2026

![Gemiddelde CPU-belasting na elke test en de doellijn van 60 procent](gemiddelde.svg)

![Maximale CPU-belasting per test](piek.svg)

| Proef | Gemiddeld vóór | Gemiddeld na | Piek na |
|---|---:|---:|---:|
| ServoControl 1 | 66% | 65% | 72% |
| ServoControl 2 | 65% | 64% | 73% |
| General1 3 | 64% | 64% | 72% |
| Vier rondes met meerdere dozen | 64% | 63% | 69% |

De vierde balk vat de vier rondes samen. De individuele meetwaarden per ronde zijn niet vastgelegd. De doellijn geldt alleen voor het gemiddelde.

## Eerdere metingen

| Testsituatie | Gemiddeld | Piek |
|---|---:|---:|
| Losse PLC | circa 80% | onbekend |
| Eerste test in de machine | circa 90% | onbekend |
| Vlak vóór wijziging van Task class idle time | circa 85% | onbekend |
| Na wijziging van 6.400 naar 3.200 µs | circa 65% | 68% |

Het verschil rond de wijziging van Task class idle time bedroeg ongeveer 20 procentpunt. Tussen de eerste machinetest en de laatste vier rondes zat circa 27 procentpunt. De belasting en testomstandigheden verschilden, waardoor dat totale verschil niet aan één aanpassing is toe te schrijven.

## Welke code veranderde?

- **Schermteksten** — FC_Steplog en OwnUtils bouwen de tekst in de testversie alleen opnieuw op bij een wijziging of lege tekst.
- **General1** — Twee lussen van 100 controles vervangen de groepsbepaling per alarm. Het Profiler-aandeel daalde van 2,720% naar 2,611%. Het totale gemiddelde bleef 64%.
- **ServoControl** — Het Profiler-aandeel ging van 6,808% naar 5,856% bij de eerste proef. Twee opnamen van proef 2 gaven 4,847% en 4,940%.
- **Collector en Stacker** — Sommige testversies laten berekeningen van gemiddelden weg. Bij Stacker wordt het gemiddelde dan niet meer bijgewerkt. De definitieve toepassing van deze varianten is onbekend.

De Profiler meet hier het aandeel van één programma. De grafieken tonen de hele CPU. Zie het [wijzigingslogboek](../../CHANGELOG.md) voor de testbestanden en regelnummers.
