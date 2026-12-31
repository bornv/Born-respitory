# Teststatus en acceptatie

## Gerapporteerd in het oorspronkelijke onderzoek (niet opnieuw live getest)

| Onderdeel | Status in gesprek |
|---|---|
| JSON en JavaScript-syntax, DST, gesimuleerde API-fouten | Gemeld geslaagd bij eerste export |
| Import/deploy op Cerbo GX, KNMI-tijd en kwartaalafronding | Gemeld geslaagd |
| VRM GET, leverancier herkennen, identieke verkoopformule schrijven en herlezen | Gemeld geslaagd; geen tariefwijziging bedoeld |
| Oude vijf energieregelingen | Gemeld uitgeschakeld, back-up met 489 nodes gemaakt, definitieve verwijdering niet bevestigd |
| Nieuwe automatische regeling | Teststand; live 2027-regeling niet bevestigd |
| Weekdagstructuur voor morgen | Semantisch identieke test toegestaan, resultaat niet beschikbaar |
| HA-melding | Lokale automatisering opgeslagen volgens gebruiker; tweede ontvanger gevraagd, aflevering/test nog niet bevestigd |
| Historie ongewijzigd | Nog geen bevestigde vergelijking voor/na |
| Werkelijke 2027-vergoeding | Niet mogelijk vóór 1 januari; factuur later verifiëren |

De private back-up, live installatiegegevens, screenshots en geheime webhook zijn bewust niet opgenomen. Behandel eerdere testclaims als gespreksverslag, niet als onafhankelijke testlog.

## Onafhankelijke offline controle van de gepubliceerde voorbeeldexport

- JSON geparseerd: 16 nodes, 15 wire-verwijzingen, alle tab/config-nodes en Catch-doelen aanwezig.
- Alle vijf Function-nodes met de JavaScript-parser gecompileerd; outputaantallen kloppen.
- Gesimuleerd 30-12-2026: automatische trigger levert geen API-output op, zelfs met fictieve livevlag aan.
- Gesimuleerd 01-01-2027: standaard testmodus levert geen API-output op.
- Offline preview 01-01-2027: KNMI 08:48–16:39; overlap 08:45–16:45, full 09:00–16:30; geen API-output.
- Publicatie: tab uit, automatische injectie uit, live en bonus uit, fictieve site-ID, geen credentials of netwerkadres. Geen echte API-call, geen echte installatie aangestuurd en geen testmelding verstuurd.
- De eerste export is NIET de laatste live export. Vergelijk met een actuele gesaneerde export voordat verdere codewijzigingen worden gemaakt.

## Open acceptatietest vóór live-inschakeling

| Scenario | Vereiste uitkomst |
|---|---|
| Prijs: positief, nul, negatief, p + fee = 0 | Correct dagspecifiek model, 10% alleen bij positief bedrag; contractuele floors afzonderlijk |
| Zonnebonuslimiet: onder, op, boven 7.500 kWh | Correct cumulatief jaarvolume, jaarwisseling, geen ongefundeerde bonus boven grens; indien teller niet betrouwbaar blijft bonus uit |
| Zonnebonusrecht andere thuisbatterij | Schriftelijke bevestiging of afrekening; geen garantie op vergoeding uit technische metingen |
| Nacht, zonsgrens en kwartier | Consistente expliciete inclusie/exclusie met leverancier bevestigd |
| Morgenprijzen vóór publicatie, later beschikbaar, ontbrekende kwartieren | Alleen wijzigen bij valide volledige planning; volgende dag vooraf correct geprijsd |
| Weekdagstructuur, zondag/maandag, jaarwisseling, DST | Test per dag zonder tariefwijziging; oorspronkelijke structuur herstellen en via GET verifiëren |
| Historie | Maak vooraf een lokaal vergelijkbaar snapshot van eerdere prijs- en energiegegevens; vergelijk exact dezelfde historische periode na wijziging. Geen reset, geen DELETE, geen overschrijving. Bekijk ook actuele/toekomstige planning afzonderlijk |
| GET/PATCH timeout, HTTP/API-fout, onduidelijk resultaat | Stoppen, eerst readback, foutcategorie/oorzaak, geen automatische dubbele PATCH |
| Herstart of internetuitval | Geen write met oude/onvolledige gegevens; betrouwbare hervatting of foutstop |
| Handmatige wijziging of tweede regelaar | Detecteren, niet ongezien overschrijven; alleen overeengekomen veld |
| HA niet bereikbaar, webhookfout, ontvanger 1 en 2 | Lokale foutstatus blijft; gecontroleerde testnotificatie bij beide ontvangers, geen geheime inhoud |
| Herstel na fout | Een duidelijke herstelmelding als de storing echt opgelost is; geen herhaalde meldingsstorm |
| Eerste 2027-dag en eerstvolgende afrekening | Vergelijk gelijk kwartaal in verschillende systemen; verifieer vergoeding, nog geen claim op basis van simulatie |

Geen live test starten door dit bestand uit te voeren. Gebruik eerst offline mocks, vervolgens een afzonderlijk geautoriseerde, reversibele praktijkcontrole; leg exacte resultaten en onbevestigde punten vast.

## Nieuwe opgeslagen exports — 31 december 2026

De weekplanning-export en daaropvolgende timeoutfix-export zijn beschikbaar gekomen. De nieuwste opgeslagen export (testmodus, niet de teruggelezen productieconfiguratie) is als `flows/2027-weekplanning-timeoutfix.example.json` geanonimiseerd. De twee originele exports verschillen alleen in de Function-nodes 'Bereken KNMI-dag + schrijfpoort' en 'Audit + storing / herstel'. De oudere basis blijft behouden.

**Gerapporteerd in het oorspronkelijke gesprek, niet onafhankelijk live geverifieerd:** 59 beveiligingstests en 730 dagplanningstests geslaagd, werkelijke VRM-leescontrole, pushmeldingen aan beide ontvangers bevestigd, werkelijke VRM-time-out alleen gesimuleerd. De gesprekshistorie meldt daarna dat de 2027-regeling live is gezet, zonder verandering van 31 december-prijzen; alle 96 koop- en verkoopprijzen zouden zijn gecontroleerd. De twee nieuwe agenda-controles voor prijzen op vandaag/morgen zijn daar aangekondigd. Geen echte 2027-afrekening of live flow is hier teruggelezen. De jaarvolumeteller en wettelijke minimumvergoeding zijn nog niet geïmplementeerd; een digitale meter is slechts een nieuw voorstel. 

**Onafhankelijke offline controle van de nieuwste gesaneerde export:** 27 nodes, 8 Function-nodes syntactisch gecompileerd, 30 geldige wire-verwijzingen, 12 geldige Catch-doelen, alle tab/config-referenties gecontroleerd. Automatische injecties uit, tab uit, live en bonus uit, fictieve site-ID, lege webhook, debug uit, lokale logbestandsnaam vervangen. Mock-scenario's:

| Scenario | Uitkomst |
|---|---|
| Auto-trigger op 31 december 2026 met fictieve livevlag | Geslaagd: geen API-uitvoer |
| Preview 1 januari 2027 | Geslaagd: zeven weekdagen, zonvenster 08:45–16:45, morgen 2 januari |
| Wiskundige bonusformule bij positieve, nul- en negatieve marktprijs | Geslaagd in JavaScript; VRM-parser/afrekening afzonderlijk controleren |
| Verlopen aanvraag in testmodus | Geslaagd: één melding, geen herhaalde melding |
| Eerste handmatige trigger waarop verlopen aanvraag wordt aangetroffen | Geslaagd: stopt zonder API-uitvoer |
| Vertraagde GET-respons nadat een nieuwe handmatige aanvraag gestart is | **Mislukt: een oude respons kan een nieuwe gesimuleerde PATCH-uitvoer veroorzaken.** Geen echte API-call uitgevoerd. |

De time-out is verbeterd ten opzichte van het voorstel van 30 december, maar de respons-correlatie ontbreekt nog steeds in de opgeslagen export. Laat het gepubliceerde voorbeeld uit. Bij een onzekere schrijfactie in een live installatie: controleer het werkelijke opgeslagen schema en voorkom een nieuwe aanvraag zolang oude antwoorden nog kunnen arriveren. Repareer en test unieke correlatie of een veilig equivalent in alle fasen (read, patch, verify). De onderliggende VRM-node moet aantoonbaar de identificatie doorgeven; niet aannemen.

Aanvullende open punten: in een rolling week worden alle dagen vooruit berekend; bevestig daadwerkelijke VRM-weekdagcodering, goed gedrag als morgenprijzen pas later verschijnen, de omschakeling rond middernacht en bij zomer-/wintertijd, bonusjaargrens (betrouwbare meter en persistentie; geen reset van historische data), werkelijk geldende wettelijke minimumvergoedingen, en herstelmelding bij een daadwerkelijk bevestigde nieuwe respons. Bewaar geen externe auditlogs of volledige API-payloads in GitHub.
