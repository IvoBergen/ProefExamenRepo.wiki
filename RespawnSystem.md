
<img width="1280" height="720" alt="BWP-VWO-Visualsheet" src="https://github.com/user-attachments/assets/21c513df-75f7-4cb5-87bc-d57997a779f5" />

Respawn System
Overzicht

Het respawn-systeem zorgt ervoor dat de speler opnieuw verschijnt wanneer hij van het level afvalt of sterft. Daarnaast houdt het systeem statistieken bij, zodat deaths en voortgang inzichtelijk blijven tijdens het spelen.

Class Diagram:
<img width="714" height="735" alt="Schermafbeelding 2026-02-16 102225" src="https://github.com/user-attachments/assets/a868c5ce-14fb-4b1f-b715-dc7b065cc9ec" />

Het onderstaande klassendiagram laat de structuur van het respawn-systeem zien en hoe de verschillende scripts met elkaar samenwerken.

Belangrijkste verantwoordelijkheden:

RespawnSystem

Detecteert wanneer de speler het level verlaat of sterft.

Verplaatst de speler naar de huidige respawn-locatie.

Checkpoint System

Houdt bij welk checkpoint actief is.

Update de respawn-positie wanneer een nieuw checkpoint wordt bereikt.

PlayerStatsTracker

Houdt deaths en tijd bij.

Wordt aangeroepen wanneer een respawn plaatsvindt.

Visual Sheet – Respawn System

De visual sheet toont de flow van het systeem in gameplay.

Gameplay flow:

Speler beweegt door het level.

Speler bereikt een checkpoint → nieuwe respawn locatie wordt opgeslagen.

Speler valt van het level of sterft.

RespawnSystem wordt geactiveerd.

Speler verschijnt opnieuw op het laatste checkpoint.

Death counter wordt verhoogd en gameplay gaat verder.

Functionaliteit: Van het level af vallen

In het spel moet de speler van het level kunnen vallen. Dit is een belangrijke gameplay-mechanic omdat:

Het zorgt voor uitdaging en risico.

Het dwingt de speler om platforming zorgvuldig uit te voeren.

Het maakt checkpoints noodzakelijk en betekenisvol.

Wat gebeurt er bij vallen?

Wanneer de speler onder een bepaalde Y-positie komt of een respawn trigger raakt:

De speler wordt als “dead” gemarkeerd.

Het aantal deaths wordt verhoogd.

De speler wordt verplaatst naar het laatste checkpoint.

De gameplay wordt hervat zonder het level opnieuw te laden.

Waarom dit systeem belangrijk is

Het respawn-systeem draagt bij aan:

Betere spelerservaring (geen volledige level reset).

Meetbare voortgang (deaths en tijd).

Duidelijke gameplay feedback.

Ondersteuning van level design met checkpoints.