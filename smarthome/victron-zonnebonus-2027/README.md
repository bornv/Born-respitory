# Victron Dynamic ESS × Zonneplan — Zonnebonus 2027

**Status: geanonimiseerde overdracht, bijgewerkt 31 december 2026. Voorbeelden niet automatisch inschakelen.**
Dit is een geanonimiseerde technische overdracht van het Smart Home-onderzoek. Geen productie-export, geen live installatieconfiguratie en geen toegangsmiddelen. De historische basis is afzonderlijk bewaard. Een nieuwere opgeslagen weekplanning/timeoutfix-export is toegevoegd; dit blijft een gesaneerd voorbeeld, niet de teruggelezen productieconfiguratie.

## Doel en afbakening

- Laat Dynamic ESS de energieplanning uitvoeren; Node-RED op Venus OS gebruikt de juiste verkoopprijs voor de relevante kwartieren.
- Gebruik dagelijkse KNMI-zonuren voor Midden-Nederland (De Bilt), inclusief Europe/Amsterdam en zomer-/wintertijd.
- Houd de aankoopprijs, SoC, batterijcapaciteit, laad- en ontlaadlimieten, EV-sturing, ESS-modus en andere instellingen buiten de schrijfopdracht.
- Geen aparte EV-regeling in deze flow. Vermijd concurrerende tariefregelaars.
- Bewaar historische metingen, kosten en prijsgegevens. Tariefplanning voor toekomst en historische rapportage zijn verschillende zaken: deze eis is nog niet end-to-end geverifieerd.
- Meld fouten én herstel via lokale Home Assistant-pushmeldingen aan twee lokaal geselecteerde ontvangers. Geef een begrijpelijke oorzaak, geen geheimen of persoonsgegevens.

## Onderzoek: prijzen vanaf 1 januari 2027

Definieer p als kale marktprijs in EUR/kWh; niet een reeds all-in tarief.

| Onderdeel | Model voor het onderzoek |
|---|---|
| Inkoop, eerste belastingschijf | (p + 0.08802) × 1.21 + 0.02; ongeveer p × 1.21 + 0.1265. |
| Verkoop buiten bonusuren, boven jaargrens of zonder bonusrecht | p |
| Bonusuren, gerechtigd, p + 0.0165 > 0 | (p + 0.0165) × 1.10 |
| Bonusuren, gerechtigd, p + 0.0165 ≤ 0 | p + 0.0165; geen negatieve 10%-bonus. |

Rekenvoorbeeld vóór eventuele wettelijke/contractuele correcties:

| p | Overdag bij bonusrecht | Buiten bonusuren |
|---:|---:|---:|
| 0.20 | 0.23815 | 0.20 |
| 0.10 | 0.12815 | 0.10 |
| 0.00 | 0.01815 | 0.00 |
| -0.01 | 0.00715 | -0.01 |
| -0.05 | -0.03350 | -0.05 |

De oorspronkelijke lineaire dagformule is **niet exact voor negatieve waarden**. Vanaf 2027 vallen beide bonusdelen onder de gezamenlijke limiet van 7.500 kWh per kalenderjaar. Een wettelijke minimumvergoeding per kwartier en de niet-negatieve gemiddelde maandvergoeding zijn niet volledig in een enkele lineaire VRM-formule uit te drukken. Geen claim dat de planner dezelfde bedragen oplevert als de definitieve factuur. Verifieer werkelijke contracttarieven en belasting bij ingebruikname. De officiële bonusinformatie sluit de eigen Zonneplan-batterij uit; toepasselijkheid op andere thuisbatterijen en eventuele energiebelastingcorrectie zijn afzonderlijke, nog te bevestigen onderwerpen. Niet afleiden uit het ontbreken van batterijuitlezing. Voorlopig geen netexport vanuit de batterij forceren.

## Update 31 december 2026

De nieuwste opgeslagen test-export berekent zeven afzonderlijke weekdagen vooruit, met een **afzonderlijke dagindeling voor vandaag en morgen**. De dagformule is uitgebreid tot `(p+fee)+0.05*((p+fee)+abs(p+fee))`, wiskundig gelijk aan 10% extra alleen bij een positieve basis. De oorspronkelijke lineaire formule is dus historisch; de nieuwe formule lost niet de wettelijke minimumvergoeding, factuurcorrecties of het jaarvolume op.

Nieuw: time-outcontrole vóór vroege exits, lokale append-only auditlog, fout- en herstelstatus, lokale HA-webhook voor notificaties en afzonderlijke testtrigger. De nieuwste opgeslagen export heeft de flow in teststand; de oorspronkelijke Work-chat meldt later live-activatie en succesvolle meldingen aan beide ontvangers. Dat is een gerapporteerde status, geen onafhankelijk geverifieerde live-export of praktijktest. De publieke versie blijft volledig uit.

**Belangrijk open punt:** in een onafhankelijke mock op de nieuwste opgeslagen export kan een vertraagd antwoord op een oude VRM-aanvraag na een nieuwe handmatige aanvraag nog een PATCH-uitgang veroorzaken. Vóór productiegebruik moet de actuele flow requestcorrelatie/veilig herstel aantoonbaar afhandelen. Zie [testresultaten](TESTS.md#nieuwe-opgeslagen-exports--31-december-2026).

Een digitale jaarmeter is voorgesteld om totale teruglevering, teruglevering tijdens bonusuren, resterend volume en drempelmeldingen te volgen. Er is nog geen getoetste implementatie: het correcte meetpunt, eenheden, tellerpersistentie, reset uitsluitend van het nieuwe jaarvolume en eventuele leveranciersafwijkingen zijn open. Geen veronderstelde D-Bus- of MQTT-paden.

## Dagplanning en morgenprijzen

De historische basis bevat alle 365 dagparen uit de KNMI-tabel voor 2027 en kiest voor het gehele weekrooster dezelfde dagindeling. Voor 1 januari geeft deze tabel 08:48–16:39; overlap-afronding naar kwartieren geeft [08:45,16:45), volledige kwartieren [09:00,16:30). Dit betreft een gekozen benadering, niet een bevestiging van de afrekenmethode van Zonneplan.

Die eerste versie rekent uitsluitend met vandaag. Een dagschema pas rond middernacht veranderen kan de vooruitkijkende ESS-planning van morgen vertekenen. Onderzoek daarom of de geïnstalleerde VRM API-versie per weekdag afzonderlijke tijdvakken accepteert. Nadat morgenprijzen beschikbaar zijn (tijdstip niet hard coderen; 14:00 was een indicatieve aanname), bereken zowel vandaag als morgen met de bijbehorende kalenderdatum en leg de volledige gewenste toekomstige planning vooraf vast. Controleer overgang zondag/maandag, 31 december/1 januari, lokale tijd/DST en 23/25-uursdagen, incomplete prijzen en na een herstart. Een goed opgeslagen dagschema bewijst op zichzelf niet dat VRM morgen correct waardeert. De 2027-regeling moet uit blijven totdat dit is gevalideerd.

## Architectuur en veiligheid

Historische flow: inject → bereken dag en schrijfpoort → GET Dynamic ESS-instellingen → valideer leverancier, site en 15-minuteninterval → vergelijk bestaand/gewenst → PATCH uitsluitend verkoopformuleschema → GET en vergelijk → debug/foutstop.

- Alleen schrijven als kalenderjaar, lokale configuratie en expliciete live-toestemming geldig zijn; standaard uit.
- Geen onnodige writes, bij een onzeker resultaat eerst teruglezen. Bij afwijking of timeout stoppen en handmatige controle verlangen. Geen onbeperkte automatische retries.
- Houd vorige schema lokaal achter de hand. Stoppen herstelt het vorige schema niet automatisch.
- Bewaak dubbele schrijvers, handmatige wijzigingen, versie van de VRM-nodes en API-responsschema; overschrijf dit niet blind.
- Gebruik least-privilege toegang, credentials alleen in lokale Node-RED credential store. Publiceer nooit live flow-exports, config/credential files, API-tokens, webhooks, IP-adressen, site-ID's, serienummers, installatiegegevens, logs met gevoelige payloads of screenshots.
- Foutmeldingen: stuur een beperkte, gesaneerde foutcategorie, tijd, fase en oorzaak. Geen volledige request/response, stacktrace, headers, token of netwerkgegevens. Local-only webhook, POST, willekeurige lokale geheime ID; geen verbinding vanaf internet. Webhook mag uitsluitend notificaties maken. Tweede ontvanger en herstelmelding testen; bij uitval van HA ook lokale foutstatus behouden.

## Bestanden

- `flows/2027-weekplanning-timeoutfix.example.json`: nieuwste opgeslagen weekplanning plus timeoutfix, 27 nodes en 8 Function-nodes, gesaneerd en uitgeschakeld. Zie de aanvullende regressietest; niet live deployen.
- `flows/2027-baseline.example.json`: eerste opgeslagen generieke Node-RED-export. De vijf Function-nodes en KNMI-data zijn inhoudelijk behouden. Voor publicatie tab uitgeschakeld, auto-injectie uitgezet, site-ID op 000000, live- en bonusvlag uit gezet en waarschuwingen toegevoegd. Niet de actuele live versie. Oude instructie in commentaar is historisch, niet een activeringsadvies.
- `home-assistant/notification.example.yaml`: generiek lokaal notificatievoorbeeld met placeholders, twee ontvangers. Niet rechtstreeks deployen zonder lokale waarden en verificatie.
- `TESTS.md`: gerapporteerde eerdere tests, onafhankelijk uitgevoerde veilige checks en open acceptatiepunten.
- [`patches/vrm-timeout-notification.md`](patches/vrm-timeout-notification.md): aangeleverd voorstel voor eenmalige time-outmelding, 7 offline mock-tests voor de timeoutmelding geslaagd; aanvullende late-responstests 1/3 geslaagd, requestcorrelatie nog oplossen; niet live toegepast.

## Overdracht voor volgende AI/codetool

Lees eerst deze README en TESTS.md. Voordat een nieuwe batch of aanpassing begint, controleer de huidige Git-status en leg de taak vast in het projectlog/PR. Laat bestaande live regelingen en geschiedenis ongemoeid. Gebruik een actuele, lokaal gesaneerde export als bron, niet een reconstructie op basis van deze conceptdocumentatie. Werk in testmodus; pas na bevestigde acceptatiepunten en expliciete toestemming live wijzigingen toe. Geen nieuwe sleutels aanmaken of installatie benaderen voor deze repository-overdracht.

## Openbare bronnen

- [Zonneplan productvoorwaarden 2027](https://www.zonneplan.nl/energie/wijzigingen-in-onze-productvoorwaarden-2027)
- [Zonneplan Zonnebonus](https://www.zonneplan.nl/energie/zonnebonus)
- [KNMI zonopkomst en zonsondergang 2027](https://cdn.knmi.nl/system/downloads/files/000/000/081/original/tijden_van_zonopkomst_en_-ondergang_2027.pdf)
- [Victron Dynamic ESS handleiding](https://www.victronenergy.com/media/pg/Dynamic_ESS/en/setup-and-configuration.html)
- [victron-vrm-api (community Node-RED package)](https://github.com/dirkjanfaber/victron-vrm-api)

De Zonneplan-voorwaarden en bonuspagina en Victron-handleiding zijn voor deze overdracht op 30 december 2026 nagekeken. Andere bronnen horen bij het oorspronkelijke onderzoek; controleer de versie en gebruiksrechten bij hergebruik. De overdracht heeft geen wijzigingen op een live energie-installatie uitgevoerd.
