# Kilometerregistratie

Een eenvoudige kilometerregistratie voor zzp'ers en ondernemers. Het is één statische webapp
(HTML, CSS en JavaScript, geen build en geen server) die werkt in elke moderne browser op
Windows, macOS, Linux, Android en iOS.

## Gebruiken

**Online:** open de gehoste versie (zie "Delen") en kies in je browser "Installeren" of
"Zet op beginscherm" om hem als app te gebruiken. Daarna werkt hij ook offline.

**Lokaal:** start in deze map een willekeurige webserver, bijvoorbeeld

    python3 -m http.server 8080

en open http://localhost:8080. Dubbelklikken op `index.html` werkt ook, maar dan is
installeren/offline niet beschikbaar.

## Privacy

- Al je ritten, klanten en instellingen staan alleen in de opslag van je eigen browser
  (localStorage). Er is geen account en er wordt niets naar een eigen server gestuurd.
- Voor adres-suggesties en afstandsberekening worden de ingetypte adressen wel naar
  OpenStreetMap Nominatim en de publieke OSRM-server gestuurd.
- Browserdata kan verdwijnen (cache wissen, ander apparaat). Gebruik daarom regelmatig
  **Back-up downloaden**. Een back-up kun je op een ander apparaat importeren.

## Delen

Het is een statische site, dus elke gratis statische host werkt:

- **GitHub Pages:** zet deze map in een repository, kies *Settings → Pages → Deploy from branch*.
- **Netlify / Cloudflare Pages:** sleep de map in het dashboard.

Let op bij grootschalig gebruik: de publieke Nominatim- en OSRM-servers zijn bedoeld voor
beperkt gebruik (zie het gebruiksbeleid van OpenStreetMap). Bij veel gebruikers is een
eigen of commerciële geocoder/routeservice nodig.
