# RoboPacker_NewPLC · C-tech

Wijzigingslogboek van de PLC-migratie, 1 t/m 23 december 2026. De datums volgen de projectnotities in Nederlandse tijd. Bij **gemeld** is de precieze uitvoeringsdatum onbekend. Een testversie of simulatie bewijst geen installatie op de machine.

De besturing is overgezet van de Panel PC naar een aparte PLC met bedieningsscherm. Bij de eerste machinetest lag de CPU-belasting rond 90%. Bij de laatste vier rondes met meerdere dozen was het gemiddelde **63%** en de piek **69%**. Het gemiddelde lag 3 procentpunt boven het doel van 60%. De testomstandigheden verschilden per meting.

## 01-12-2026

- **Besturing** — In Automation Studio 4.12 is de besturing van de Panel PC `5PPC2200_AL14_000` overgezet naar de B&R `X20CP1686X` met Automation Runtime S4.93.
- **Bediening** — De bestaande visualisatie `panel1` is behouden en gekoppeld aan het aparte paneel `6PPT80.121E-10A`. De scheiding tussen PLC en bediening maakt uitbreiding met meerdere schermen eenvoudiger.
- **Projectcontrole** — Na aanpassing van de hardwareconfiguratie en schermkoppeling gaf de rebuild geen fouten.

## 02-12-2026

- **CompactFlash, onderzoek** — De offline installatie vroeg 489 MiB bij 488 MiB beschikbaar. Verlaging van de minimale gebruikerspartitie van 500 naar 400 MiB was een voorstel. De uiteindelijke instelling is niet bevestigd.

## 03-12-2026

- **Configuratiecontrole** — POWERLINK, VC Mapping en de activering van `panel1` zijn gecontroleerd. De vergeleken aandrijfconfiguraties ST20 t/m ST35 kwamen overeen met het oude project.

## 04-12-2026

- **Netwerktest** — De laptop is via IF2 aangesloten. Voor de schermtest is IF3 tijdelijk van POWERLINK naar Ethernet omgezet. Na eerdere time-outs beantwoordde de PLC vier van vier pingverzoeken. Dit bevestigde de netwerkverbinding.

## 07-12-2026

- **CANopen** — De geplande X20IF1072 uit de testkopie is vervangen door de oorspronkelijke X20IF1041-1. Daarmee konden de bestaande Lenze i550-aandrijvingen eenvoudiger worden gekoppeld.
- **I/O** — De groep vanaf `8EI4X5HWT10.0700` tot en met `gantryrot` is onder POWERLINK gekoppeld. De overige losse modules zijn via X2X gekoppeld. Resultaat bij de rebuild was 0 ongekoppelde modules en 0 fouten.

## 08-12-2026

- **Recepten, onderzoek** — Het scherm herkende de USB-stick bij een update, maar de receptenlijst bleef leeg. De vergeleken bestandskoppelingen in het oude en nieuwe project kwamen overeen.

## 09-12-2026

- **USB en recepten** — De stick is van het scherm naar IF4 op de PLC verplaatst. De receptenlijst werd zichtbaar op het scherm.
- **Machineconfiguratie** — Na een nieuwe projectoverdracht verdween de melding `No machine configuration file loaded`.
- **CPU, nulmeting** — Bij de losse PLC-test was de gemiddelde belasting circa 80%. Bij de eerste test in de machine was dit circa 90%.

## 10-12-2026

- **CANopen, vergelijking** — Bij 1 Mbit/s traden een RPDO-time-out (F8291) en een CAN-busfout (W8183) op. Bij de test op 500 kbit/s verdween de RPDO-time-out. De definitieve bussnelheid is niet vastgelegd.

## 11-12-2026

### FG-encoder via de PLC · commitdatum

- **Aanleiding** — De ACOPOS kan de FG-encoder op de lokale X2X-bus van de PLC niet rechtstreeks als netwerkencoder uitlezen.
- **Wijziging** — Met `Conf.Sepa.General.EncoderViaPlc` ingeschakeld zet de PLC verschillen in de tellerstand om naar millimeters (80 telstappen per mm). De onderste invoerband van de separator volgt de virtuele as `gVAxSeInBot`. De standaardwaarde `FALSE` behoudt de bestaande POWERLINK-route.
- **Diagnose** — Alarm 147 meldt ook een mislukte initialisatie van de netwerkencoder. Voor de virtuele as geldt een opstartlimiet van 20 seconden.
- **Afbakening** — De I/O-koppeling, asconfiguratie en POWERLINK-instellingen vallen buiten deze commit. De pdf bevestigt geen PLC-transfer of machinetest op 11 december. Zie ook de [melding van 17 december](#17-12-2026).
- **Bron** — [Volledige wijziging ae22bb3e met codeverschillen](docs/hardware/ae22bb3e_FG-encoder-via-PLC.pdf) · 9 bestanden, 235 regels toegevoegd en 1 verwijderd.

## 14-12-2026

- **Taakplanning** — `Task class idle time` is gewijzigd van 6.400 naar 3.200 µs. Rond deze wijziging daalde de gemeten belasting van circa 85% naar circa 65%, met een piek van 68%. De 85% is de meting vlak voor de wijziging, los van de eerste machinetest.

## 15-12-2026

- **Separatorband** — De band werkte handmatig, maar stond tijdens de droogtest stil. Na het inschakelen van de doossimulatie op de HMI draaide de band weer. De testinstelling verklaarde de stilstand. Er is hiervoor geen codewijziging vastgelegd.

## 16-12-2026

- **Collector, testproject** — In `Collector_Cyclic_test.st` (641–647) bleven de meetwaarden bewaard en vervielen de som en het gemiddelde. De rebuild gaf 0 fouten.
- **HMI, testproject** — In `FC_Steplog_HMI_test.st` (107–114) en `OwnUtils_HMI_test.fun` (25–26) wordt schermtekst alleen opnieuw opgebouwd als deze leeg of gewijzigd is. Voorheen gebeurde dit iedere cyclus.

## 17-12-2026

### Hardware en communicatie, gemeld

- **Voeding** — De zekering van 0,5 A is vervangen door een instelbare beveiliging met een bereik van 1–8 A. De werkelijk ingestelde waarde is niet vastgelegd.
- **CANopen** — De verbinding met de i550-aandrijvingen is als werkend gemeld na een alternatieve oplossing. De precieze oplossing is niet beschreven.
- **FG-encoder** — Voorheen las de ACOPOS-regelaar de encoder van de vouwlijmmachine rechtstreeks via POWERLINK. Na verplaatsing van de encodermodule naar de X2X-bus leest de PLC de teller iedere cyclus. De PLC rekent 80 telstappen om naar 1 mm en geeft de positie door aan de virtuele as `gVAxSeInBot`. De onderste invoerband volgt deze as.
- **Reset en diagnose** — Na een reset neemt de virtuele as de actuele positie over om een sprong te voorkomen. Alarm 147 meldt een encoderfout of een opstarttijd van de as boven 20 seconden. `EncoderViaPlc` staat standaard uit om de bestaande werkwijze op oudere machines te behouden.

### CPU-tests met dozen

| Proef | Gemiddelde vóór | Gemiddelde na | Piek na |
|---|---:|---:|---:|
| ServoControl 1 | 66% | 65% | 72% |
| ServoControl 2 | 65% | 64% | 73% |
| General1 3 | 64% | 64% | 72% |
| Vier rondes met meerdere dozen | 64% | 63% | 69% |

- **ServoControl** — Het aandeel in de Profiler ging van 6,808% naar 5,856% bij test 1. Twee opnamen van test 2 gaven 4,847% en 4,940%. Deze percentages betreffen het programma, niet de totale CPU-belasting.
- **General1** — In `General1_test3.st` (359–364) vervangen twee lussen van 100 controles één lus die per alarm de groep bepaalde. Alle 200 controles van de vorige testversie bleven behouden. Het Profiler-aandeel daalde van 2,720% naar 2,611%. Het totale gemiddelde bleef 64%.

### Schermwisseling in ARsim

De mapp View-server, navigatieknoppen en nieuwe visualisatie werkten in de simulatie. De VNC-verbinding met de bestaande VC4-visualisatie kwam nog niet tot stand.

## 23-12-2026

- **VC4, simulatietest** — De VNC-poort is in de test van 5900 naar 5902 gewijzigd. De verbinding bleef mislukken. De oorzaak is nog niet bevestigd.
- **GitHub** — De projecttitel in [README.md](README.md) is [gewijzigd van Luc naar RoboPacker_NewPLC](https://github.com/L-D-Werfhorst/Luc/commit/75fdfe725229fedf3a9177a21be0cdce12b4b838). De repository heet nog steeds Luc.

## Testvarianten zonder bevestigde uitvoeringsdatum

Deze wijzigingen staan in het CPU-verslag. De definitieve toepassing op de machine is per variant onbekend.

| Bestand en regels | Wijziging |
|---|---|
| `General1_test2.st` 359–365 | Aantal alarmcontroles teruggebracht van 601 naar 200. |
| `General1_test2.st` 725–733 | Zoeken stopt bij het eerste geldige alarm. Voorheen werden altijd 600 controles uitgevoerd. |
| `General1_test2.st` 160–221 en `General1_test2.var` 11–24 | Logtekst wordt bij de start en bij veranderingen opgebouwd in plaats van elke cyclus. |
| `aStacker_test2.st` 13–20 | 32 filteraanroepen verwijderd. In deze variant wordt het gemiddelde niet meer bijgewerkt. |
| `Separator_Cyclic_test.st` 394–397 | Tien waarden rechtstreeks opgeteld in plaats van via een lus. |
| `FC_Steplog_CPU_test.st` 89–108 | Voor opdracht 99, stappen 0–7, vervangt een vast tekstbegin twee getalconversies. Het aantal CONCAT-aanroepen daalt van zeven naar vier. |
| `FC_Steplog_CPU_test2.st` 110–118 | Bij opdracht 99, stap 4 met standaardtekst, verlaagt een vast teksteinde het aantal CONCAT-aanroepen van vier naar twee. De tijd blijft actueel. |

## Bronnen en afbakening

- Gedateerde projectnotities van 1 t/m 23 december 2026 voor de migratie, configuratie, testopstelling en schermwisseling.
- `PLC_project_C-tech.docx` voor de hardware, FG-encoder, projectoverdracht en machinetests.
- `CPU_optimalisatie_C-tech.docx` voor de testbestanden, regelnummers, Profiler-opnamen en CPU-metingen.
- GitHub-geschiedenis van deze repository voor de projecttitel.

De eerdere PLC-wijzigingen zijn achteraf gereconstrueerd. De repository bevatte bij het opstellen geen historische PLC-bronversies waarmee elke wijziging afzonderlijk kon worden gecontroleerd.
