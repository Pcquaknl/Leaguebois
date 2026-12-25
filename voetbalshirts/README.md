# kkdikshirtjekopen — demo

Open `index.html` in een moderne browser, of serveer de map lokaal met `python3 -m http.server 8000` en open `http://localhost:8000`.

## Aanpassen

- Naam en voorbeeldverzendkosten: `CONFIG` bovenaan het script in `index.html`.
- Producten, omschrijvingen, maten, voorraad en prijzen: `SEED` in `index.html`.
- Op `#/beheer` kunnen prijzen en voorraad voor de demo in de huidige browser worden aangepast; dit gebruikt localStorage. De resetknop herstelt de voorbeelddata.
- De acht modelbeelden in `models.webp` zijn AI-gegenereerde impressies op basis van de door de gebruiker aangeleverde portretfoto. De aanvullende shirtillustraties zijn SVG-placeholders. Er zijn geen officiële productfoto's of clublogo's.

## Voor livegang

Een beveiligd productbeheer met database en echte voorraadreservering, eigen productfoto's en gecontroleerde productinformatie, payment service provider met veilige serververificatie, orderopslag en bevestigingsmails, verzendtarieven en vervoerder, bedrijfsgegevens en klantenservice, privacybeleid, algemene voorwaarden en een definitief retourbeleid zijn nodig. Een server moet prijzen en voorraad bij checkout opnieuw controleren. De demo-checkout verwerkt geen betaling en verstuurt of bewaart geen ingevulde gegevens.
