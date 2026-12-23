[Project](../../README.md) / Storingen

# Storingen en testbevindingen

## Open of gedeeltelijk opgelost

| Eerste melding | Symptoom | Wat is getest? | Wat ontbreekt? |
|---|---|---|---|
| 02-12-2026 | Offline installatie op CompactFlash vroeg 489 MiB bij 488 MiB beschikbaar. | Een verlaging van de minimale gebruikerspartitie van 500 naar 400 MiB was voorgesteld. | De uiteindelijke oplossing en partitie-instelling zijn onbekend. |
| 10-12-2026 | Lenze i550 gaf F8291 en W8183 bij 1 Mbit/s. | Bij 500 kbit/s verdween de RPDO-time-out. Op 17 december is werkende communicatie gemeld. | De definitieve snelheid en de toegepaste oplossing zijn niet vastgelegd. |
| 17-12-2026 | De bestaande VC4-visualisatie bleef onbereikbaar vanuit ARsim. | mapp View en de navigatie werkten. De wijziging van de VNC-poort van 5900 naar 5902 op 23 december herstelde de verbinding niet. | Oorzaak en geslaagde wissel tussen beide visualisaties. |

## Opgelost in de beschreven test

| Datum | Symptoom | Actie en resultaat |
|---|---|---|
| 04-12-2026 | Pingverzoeken liepen af. | Na controle van de netwerkverbinding kwamen vier antwoorden binnen. De precieze oorzaak is onbekend. |
| 07-12-2026 | Modules hadden geen koppeling. | Na verdeling over X2X en POWERLINK bleven nul ongekoppelde modules over. |
| 09-12-2026 | Het scherm toonde geen recepten. | USB-stick naar IF4 van de PLC verplaatst. De lijst verscheen. |
| 09-12-2026 | No machine configuration file loaded | Project opnieuw overgezet. De melding verdween. |
| 15-12-2026 | De separatorband draaide handmatig maar stond stil bij de droogtest. | Doossimulatie ingeschakeld op de HMI. De band draaide weer. |

Een werkende test bevestigt het resultaat onder de beschreven omstandigheden. De open documentatiepunten staan in de [takenlijst](../../TAKEN.md).

[Terug naar de tijdlijn](../../CHANGELOG.md)
