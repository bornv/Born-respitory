# VRM-time-out zichtbaar maken — voorstel 30 december 2026

**Status: aangeleverd wijzigingsvoorstel, offline gecontroleerd op de historische voorbeeldflow. Niet live toegepast.** De laatste productie-export ontbreekt. Dit document bevat uitsluitend generieke code en geen installatiespecifieke gegevens.

**Update 31 december:** de latere opgeslagen timeoutfix-export is beschikbaar als [uitgeschakeld voorbeeld](../flows/2027-weekplanning-timeoutfix.example.json). Pas onderstaande oude patch niet opnieuw toe op die versie. De verbeterde timeoutcontrole is daarin al aanwezig; de aanvullende [regressietest](../TESTS.md#nieuwe-opgeslagen-exports--31-december-2026) laat zien dat het correlatieprobleem nog niet aantoonbaar is opgelost.

## Probleem

In Function-node `Bereken KNMI-dag + schrijfpoort` zet een verlopen aanvraag `zpHalted` op true zonder melding; daaropvolgende automatische runs stoppen stil. De voorgestelde wijziging rapporteert de fout eenmalig via uitgang 2 en houdt de foutstop in stand.

Verwijder dit bestaande blok (controleer vóór toepassing of de actuele versie nog exact overeenkomt):

```js
if(pending){
    // A previous request may have timed out after applying. Stop and require a manual read before retrying.
    flow.set('zpHalted',true);flow.set('zpPending',null);
}
```

Voeg het volgende direct vóór `if(!manual && !is2027){` in, ná de definitie van `report` en de preview-return. De in de chat automatisch als hyperlink weergegeven JavaScript-property `verlopen.at` is hersteld naar gewone JavaScript.

```js
// VRM gaf geen (volledig) antwoord binnen 10 minuten: stoppen EN eenmalig melden.
const verlopen=flow.get('zpPending');
if(verlopen && Date.now()-verlopen.at>=600000){
    flow.set('zpHalted',true);flow.set('zpPending',null);
    const melding=report('GESTOPT - VRM TIME-OUT',{
        fase:verlopen.stage,
        aangevraagd:new Date(verlopen.at).toISOString(),
        reden:verlopen.stage==='read'
            ?'VRM antwoordde niet bij het uitlezen. Er is niets gewijzigd.'
            :'VRM antwoordde niet tijdens of na het schrijven. Onzeker of de verkoopformule is opgeslagen.',
        actie:'Controleer de verkoopformule in VRM en druk daarna op Controle / nu uitvoeren.'
    });
    node.status({fill:'red',shape:'ring',text:'VRM time-out • handmatige controle'});
    if(!manual)return [null,melding];
    node.send([null,melding]);
}
```

## Offline controle op de historische voorbeeldflow

- Exact één match van het oude blok en één positie voor invoeging.
- De aangepaste Function-node compileert; de historische export blijft ongewijzigd.
- 7/7 mock-scenario's geslaagd met een fictieve klok, context en Node-RED-uitgangen:
  - Na precies 600000 ms in read-, patch- of verify-fase: één foutmelding, geen API-uitgang, pending gewist, halted true. Bij een volgende auto-trigger geen tweede melding.
  - Na 599999 ms: eerdere aanvraag blijft in behandeling.
  - Handmatige trigger na verlopen patch in testmodus: foutmelding plus nieuwe GET, zonder schrijftoestemming.
  - Preview blijft een preview; testmodus meldt een verlopen aanvraag ook.
- Geen werkelijke timer, VRM-call, HA-melding of live flow getest.

## Nog te verifiëren vóór toepassen

- Detectie gebeurt op de eerstvolgende niet-preview trigger na verstrijken van de termijn; dit is geen zelfstandige timeout-timer. Controleer de werkelijke triggerfrequentie. De termijn geldt vanaf de tijdstempel van de aanvraag, niet afzonderlijk per fase.
- De handmatige trigger gaat na de melding verder naar een nieuwe GET; indien live ingeschakeld kan de oorspronkelijke downstream-logica daarna alsnog schrijven. Eerst de echte verkoopformule controleren, bij twijfel testmodus of een strikt read-only controle gebruiken.
- Controleer de correlatie van late VRM-antwoorden met het oorspronkelijke verzoek. De basis controleert fase en andere velden maar heeft geen bewezen unieke requestcorrelatie; vertraagde antwoorden kunnen na een handmatige nieuwe aanvraag in dezelfde fase terechtkomen. Test dit vóór live gebruik.
- Test dat uitgang 2 de fout veilig doorstuurt naar beide HA-ontvangers, inclusief eenmaligheid, lokale fallback, herstelmelding en geen volledige payload met installatiegegevens. De patch zelf levert geen HA-aflevering of herstelmelding.
- Laat de regeling en automatische injectie uit zolang de actuele export, dagplanning en overige acceptatiepunten niet zijn geverifieerd. Zie [TESTS.md](../TESTS.md).

## Aanvullende offline test — 31 december 2026

De gemockte Function-nodes van de **historische voorbeeldexport** zijn in een geïsoleerde JavaScript-test uitgevoerd (geen netwerk/API, fictieve site en klok). Bij de aangeleverde timeoutwijziging zijn drie gevallen van vertraagde antwoorden apart getoetst:

| Geval | Verwacht | Waargenomen |
|---|---|---|
| Vertraagd GET-antwoord nadat de aanvraag gestopt is, vóór een nieuwe aanvraag | Negeren | Geslaagd: geen uitvoer |
| Vertraagd GET-antwoord na een nieuwe handmatige aanvraag, gesimuleerde livevlag | Negeren | Niet geslaagd: oude respons kan nieuwe PATCH-uitvoer veroorzaken |
| Idem in testmodus | Negeren | Niet geslaagd: onterecht een controle-OK |

De zeven eerdere mock-tests voor de eenmalige timeoutmelding blijven geldig, maar de volledige foutafhandeling is daarmee **niet** voldoende voor live gebruik. Verifieer in de actuele export of de response-nodes een unieke aanvraagidentificatie behouden in alle fasen (read, patch, verify). Registreer die per aanvraag; accepteer uitsluitend antwoorden bij de actieve ID én fase, binnen de toegestane termijn. Als de VRM-node die informatie niet betrouwbaar beschikbaar stelt, ontwerp eerst een aantoonbaar veilige afhandeling zonder overlappende aanvragen of automatische writes na een onbekend schrijfresultaat. Test een echt vers readback alleen met de eerder overeengekomen veilige voorwaarden; geen live activering op basis van deze mock.

Test daarnaast herstel: de fout blijft zichtbaar zolang de actuele instellingen niet ondubbelzinnig zijn gecontroleerd, een oude respons mag geen herstelmelding veroorzaken, en beide notificatie-ontvangers krijgen hoogstens één storing en één bevestigd herstel per foutperiode. De actuele installatie of productie-export is niet beschikbaar geweest voor deze test.
