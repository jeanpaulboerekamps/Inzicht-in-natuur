INZICHT IN NATUUR — versie 0.1

INSTALLATIE (GitHub Pages)
1. Maak bij voorkeur een nieuwe GitHub-repository, bijvoorbeeld Inzicht-in-natuur-2.
2. Pak de ZIP uit en upload index.html, style.css en app.js naar de hoofdmap.
3. Open Settings > Pages, kies Deploy from a branch, main en / (root).
4. Open het Pages-adres zodra GitHub de publicatie gereed heeft.
De bestaande Streamlit-app hoeft niet te worden veranderd. Geen Python, GitHub Actions,
API-sleutels of aanvullende server vereist. Lokaal testen: python -m http.server 8000,
dan http://localhost:8000 (vanuit de map met index.html).

GEBRUIK
- Zoek op wetenschappelijke of gewone naam; alleen orde en lagere taxa kunnen worden gekozen.
- Klik op een resultaat. Via 'Verder inzoomen' kun je onderliggende taxa kiezen, indien de API ze teruggeeft.
- Kies alle of mijn waarnemingen en eventueel Research Grade; jouw iNat-gebruikersnaam is vooraf ingevuld.
- Klik Soortgroep verkennen. Groen = zelf gezien binnen de gekozen kwaliteitsfilter; rood = niet gevonden in een volledig opgehaalde persoonlijke lijst; grijs = onbekend.
- De kaart toont een standaardfoto van het taxon uit iNaturalist (niet noodzakelijk jouw eigen foto), naam, aantallen en fotocredit indien beschikbaar. Klik naar iNaturalist.
- Filter/sorteer zonder opnieuw op te halen. CSV bevat de gefilterde lijst, niet alleen de zichtbare kaarten.
- Opgehaalde API-pagina's blijven in IndexedDB op dit apparaat staan. Stoppen en hervatten werkt met dezelfde instellingen. Actueel ophalen start een nieuwe momentopname.
- Bij ontbrekende of onvolledige persoonlijke resultaten blijft de omlijning neutraal voor niet-confirmed soorten.

BEPERKINGEN EERSTE PROTOTYPE
- Dit is een soortenoverzicht van openbare iNaturalist-waarnemingen, niet een complete taxonomische soortenlijst. API-soortaantallen kunnen infraspecifieke waarnemingen op soortniveau groeperen.
- Maximaal 10.000 API-resultaten per zoekopdracht; bij meer een waarschuwing en advies een kleinere taxongroep te kiezen. Geen stilzwijgende volledige claim.
- iNaturalist en afbeeldingen vereisen internet bij eerste gebruik. Afbeeldingen worden door de browser geladen; geen gegarandeerde offline fotocache.
- Browseropslag is lokaal en kan door de browser gewist worden. De applicatie blijft niet rekenen als het tabblad gesloten is.
- Eerste versie met soortenkaarten; andere overzichten (wereldkaart, jaarcyclus, taxonomische collages etc.) zijn nog niet geïmplementeerd.
