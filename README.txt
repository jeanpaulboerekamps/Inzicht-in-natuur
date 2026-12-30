INZICHT IN NATUUR — versie 0.3.5

INSTALLATIE (GitHub Pages)
1. Gebruik je bestaande GitHub-repository Inzicht-in-natuur. Voor een update vervang je de vier bestanden uit de ZIP.
2. Pak de ZIP uit en upload index.html, style.css en app.js naar de hoofdmap.
3. Open Settings > Pages, kies Deploy from a branch, main en / (root).
4. Open het Pages-adres zodra GitHub de publicatie gereed heeft.
Geen Python, GitHub Actions,
API-sleutels of aanvullende server vereist. Lokaal testen: python -m http.server 8000,
dan http://localhost:8000 (vanuit de map met index.html).

GEBRUIK
- Zoek op wetenschappelijke of gewone naam; alleen orde en lagere taxa kunnen worden gekozen.
- Klik op een resultaat. Via 'Verder inzoomen' kun je onderliggende taxa kiezen, indien de API ze teruggeeft.
- Kies alle of mijn waarnemingen en eventueel Research Grade; jouw iNat-gebruikersnaam is vooraf ingevuld.
- Klik Soortgroep verkennen. Groen = zelf gezien binnen de gekozen kwaliteitsfilter; rood = niet gevonden in een volledig opgehaalde persoonlijke lijst; grijs = onbekend.
- De kaart toont eerst de standaardfoto van het taxon. Bij eigen waarnemingen haalt de app voor getoonde kaarten op de achtergrond waar mogelijk een foto uit jouw waarneming op (met de gekozen kwaliteitsfilter). Bij ontbreken of een mislukte aanvraag blijft de standaardfoto. Klik op de eigen foto om de bijbehorende waarneming te openen. Fotocredit/licentie en bron staan onder Fotobron.
- Filter/sorteer zonder opnieuw de waarnemingen op te halen. Kies Taxonomie voor hiërarchische alfabetische ordening. De app haalt ontbrekende taxonomie eenmalig per taxon in batches op; bij ontbrekende gegevens staan soorten achteraan. Hogere niveaus krijgen groepskoppen, geslacht en lagere tussenrangen staan alleen op de eerste kaart van een nieuwe groep. CSV bevat de gefilterde lijst in de gekozen volgorde.
- Opgehaalde API-pagina's blijven in IndexedDB op dit apparaat staan. Stoppen en hervatten werkt met dezelfde instellingen. Actueel ophalen start een nieuwe momentopname.
- Bij ontbrekende of onvolledige persoonlijke resultaten blijft de omlijning neutraal voor niet-confirmed soorten.

BEPERKINGEN EERSTE PROTOTYPE
- Dit is een soortenoverzicht van openbare iNaturalist-waarnemingen, niet een complete taxonomische soortenlijst. API-soortaantallen kunnen infraspecifieke waarnemingen op soortniveau groeperen.
- Maximaal 10.000 API-resultaten per zoekopdracht; bij meer een waarschuwing en advies een kleinere taxongroep te kiezen. Geen stilzwijgende volledige claim.
- iNaturalist en afbeeldingen vereisen internet bij eerste gebruik. Afbeeldingen worden door de browser geladen; geen gegarandeerde offline fotocache.
- Browseropslag is lokaal en kan door de browser gewist worden. De applicatie blijft niet rekenen als het tabblad gesloten is.
- Eerste versie met soortenkaarten, nu inclusief taxonomische sortering en eigen foto’s; andere overzichten (wereldkaart, jaarcyclus, taxonomische collages etc.) zijn nog niet geïmplementeerd.

UPDATE V0.2 (behouden)
- Bestaande IndexedDB-cache van v0.1 blijft behouden; taxonomie en eigen fotobronnen worden hieraan toegevoegd.
- Nieuwe sortering is optioneel. Het ophalen van de stamboom voor zeer grote groepen kan even duren; de fotokaarten blijven beschikbaar.
- Eigen foto’s worden per zichtbare soort in batches geladen; waar nodig wordt individueel nagezocht.
- In de browser is geen harde offline fotogarantie.

UPDATE V0.3 — WERELDWIJDE VERSPREIDING
- Zeven labels op iedere fotokaart: EU Europa, AZ Azië, NA Noord-Amerika, MA Midden-Amerika, ZA Zuid-Amerika, AF Afrika, OC Oceanië.
- Blauw = waargenomen op iNaturalist; lichtgrijs = niet gevonden in een volledig opgehaalde regionale soortenlijst; vraagteken = niet bekend of onvolledig opgehaald.
- De verspreiding betreft controleerbare openbare waarnemingen, ook bij Mijn waarnemingen. Casual is uitgesloten; als Research Grade gekozen is, tellen alleen RG-waarnemingen mee. De groene/rode soortomlijning houdt de bestaande betekenis.
- Midden-Amerika omvat Mexico, de landengte en het Caribisch gebied; die gebieden worden uitgesloten uit de Noord- en Zuid-Amerikaanse opvragen. Bermuda behoort in deze indeling tot Noord-Amerika.
- Regio's gebruiken iNaturalist Standard Places met geografische grenzen. De standaardcontinenten omvatten land en kustzone, niet alle open oceanen; locaties zonder bruikbare geografische gegevens leveren geen regionaal signaal op.
- De regiofilter toont alleen bevestigde soorten; zolang de lijst niet compleet is verschijnt een voortgangsmelding. Globale waarnemingsaantallen op kaarten en bovenaan blijven ongewijzigd. CSV bevat de gefilterde lijst én zeven regiokolommen.
- Regionale gegevens worden per geselecteerde taxongroep, kwaliteitsfilter en regio op de achtergrond opgehaald en lokaal per pagina opgeslagen. Bij heropening worden eerdere resultaten hergebruikt. Actueel ophalen start een nieuwe reeks momentopnames. Bij een onderbreking kun je de onvolledige regio's hervatten; bij de 10.000-resultatengrens kies je een kleinere taxongroep.
- Geen claim over natuurlijke verspreiding: incidentele, geïntroduceerde, in gevangenschap waargenomen of verkeerd geïdentificeerde exemplaren kunnen in de openbare waarnemingen zitten.
- Bron geografische grenzen: https://www.inaturalist.org/pages/standard+places ; API: https://api.inaturalist.org/v1/docs/ .

CORRECTIE V0.3.1
- De regiolijsten gebruiken verifiable=true. Daardoor tellen Casual-waarnemingen niet langer mee als bewijs van verspreiding. Bij selectie Research Grade wordt bovendien quality_grade=research toegepast. De overige soortenlijsten en persoonlijke aantallen blijven ongewijzigd.
- Nieuwe cacheversie uitsluitend voor regiogegevens: de oude verspreidingslijsten worden genegeerd en automatisch opnieuw opgehaald. Taxonomie, eigen foto's en bestaande soortenlijsten blijven behouden. Cache wissen is niet nodig.
- Controleerbare waarnemingen kunnen nog altijd een onjuiste determinatie bevatten; de labels zijn geen bewijs van natuurlijke verspreiding.

CORRECTIE V0.3.2 — CONSISTENTE SOORTENTELLING
- De API species_counts levert naast soorten ook hogere taxa zonder onderliggende waargenomen soorten voor de betreffende selectie, en soms hybriden. Deze zijn geen afzonderlijke soorten.
- Beide weergaven tellen uitsluitend rijen met taxonomische rang species. Waarnemingsaantallen zijn de som van die soortenrijen, niet alle waarnemingen op hogere taxonomische niveaus. iNaturalist groepeert infraspecifieke waarnemingen doorgaans onder de soort.
- Persoonlijke soorten worden uit dezelfde persoonlijke lijst bepaald, ongeacht weergave; een eigen soort die ontbreekt in een onvolledige of oudere wereldlijst blijft zichtbaar met onbekend wereldwijd aantal en een melding. Het wereldwijde totaal is dan een ondergrens.
- Geen extra API-opvragen. Bestaande soortenlijsten, taxonomie, foto’s en regionale cache blijven behouden.

CORRECTIE V0.3.3 — ALLEEN ACTIEVE SOORTEN
- Inactieve taxonrecords worden uitgesloten van beide soortenlijsten, persoonlijke tellingen, kaarten en CSV. Oude taxa worden niet automatisch samengevoegd met nieuwe.
- De API levert is_active direct mee in de soortenlijst. Nieuwe cacheversie voor de soortenlijsten omdat eerdere versies dit veld niet bewaarden; lijsten worden eenmalig opnieuw opgehaald. Geen extra verzoeken per soort. De taxonomie-, foto- en regionale caches blijven behouden.

UPDATE V0.3.4 — REGIOTOTALEN EN EIGEN LANDCODES
- Bij een gekozen regio verschijnt naast de wereldtotalen een aparte compacte regioregel. Soorten in regio zijn de actieve soorten uit het huidige overzicht die in die regio controleerbaar op iNaturalist zijn waargenomen. De wereldwijde kaarten en groene/rode omlijning houden hun bestaande betekenis.
- Waarnemingen in regio zijn werkelijk regionale controleerbare waarnemingen (Casual uitgesloten), in persoonlijke modus alleen eigen waarnemingen. Zelf gezien (overal) betekent eigen soorten uit de regionale lijst, ongeacht waar je ze zag; Zelf gezien in regio betekent dat er ook een eigen controleerbare waarneming in de regio is. Een ≥ geeft een onvolledige lijst aan. De regioregel is onafhankelijk van de tekst- en persoonlijkfilters.
- Op eigen foto’s staan maximaal drie alfabetische landcodes van alle eigen openbare waarnemingen van de soort in de gekozen soortgroep en kwaliteitsfilter; + bij meer landen, … tijdens ophalen, — bij onbekend land. De foto blijft naar de getoonde waarneming linken, Fotobron blijft zichtbaar. Landcodes gebruiken de officiële iNaturalist Standard Places (admin_level 0) en de meegeleverde plaatscodes: https://www.inaturalist.org/places/inaturalist-places.csv.zip . Geen locatie wordt gegokt op basis van vrije tekst.
- De eigen waarnemingen worden op de achtergrond per pagina opgehaald voor de gekozen taxongroep, met hervatbare lokale opslag van uitsluitend landcodes/aantallen. De resultaten worden bij Actueel ophalen vernieuwd. Ze kunnen wat langer duren bij zeer grote groepen.
- De regio-cache verandert eenmalig omdat voortaan ook aantallen worden opgeslagen; algemene soortenlijsten, foto’s en taxonomie blijven behouden.

UPDATE V0.3.5 — EIGEN WAARNEMINGEN NOG NIET OP SOORT
- Alleen bij Mijn waarnemingen + Taxonomie staan eigen openbare waarnemingen met actief taxon boven soortniveau als afzonderlijke okergele kaarten tussen de soorten. Elke kaart gebruikt de eigen foto van die specifieke waarneming, indien aanwezig, en opent de waarneming op iNaturalist. De rang en waarnemingsdatum zijn zichtbaar.
- Taxonomisch staan deze kaarten na de bekende afstammelingen van het betreffende taxon, bij dezelfde familie, tribus, geslacht of ander bekend niveau. Bij gelijke taxonomie staan nieuwere waarnemingen eerst. Een ontbrekende taxonomie wordt niet gegokt.
- Het regiofilter gebruikt voor deze afzonderlijke kaarten de locatie van de eigen waarneming, niet de verspreiding van het hogere taxon. De continentlabels voor soorten blijven ongewijzigd. De bestaande soortentotalen worden niet aangepast; het aantal nog niet tot soort gedetermineerde waarnemingen staat apart. Alleen de gekozen kwaliteitsfilter wordt gebruikt.
- Hetzelfde eigen-waarnemingenverzoek als voor de landcodes levert de benodigde foto, locatiecodes en datum; de achtergrondcache wordt eenmalig opnieuw gevuld en hervat daarna zoals voorheen. Geen extra verzoek per waarneming. De taxonomiecache wordt aangevuld voor nieuwe hogere taxa.
- CSV bevat de getoonde kaarten, met Type en Waarneming ID; voor ongedetermineerde records zijn regionale velden eigen locaties, geen verspreidingsgegevens.
