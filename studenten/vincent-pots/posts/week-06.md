# Week 6: AI verwart De Boever met een ander bedrijf

## Mijn live query

**De vraag:** Hoe zie ik alle deadlines van mijn vakken in één overzicht?

| | Eigen AI 1 (Claude) | Eigen AI 2 | Google AI-modus |
|---|---|---|---|
| Zoekopdrachten van de AI | geen zichtbaar | geen zichtbaar | geen zichtbaar |
| Pagina's die de AI las | geen zichtbaar | geen zichtbaar | geen zichtbaar |
| Genoemde bedrijven | Canvas (Kalender, Dashboard, Kalenderfeed), Google Calendar, Outlook | Canvas (Dashboard-lijstweergave, Kalender, Kalenderfeed), Google Calendar, Outlook | Canvas, Toledo/Blackboard, Smartschool, Google Classroom, Microsoft Teams |
| Zou een kenner van die markt dezelfde noemen? | Deels: Canvas wel, de agenda's niet als studie-tool | | Deels: Canvas en de leerplatforms van andere scholen |
| Wie had er moeten staan? | Mijn eigen tool. Canvas stond in alle drie de runs al, dus die ontbrak niet. Mijn tool is niet bekend buiten mezelf. | | |

**Run 2 en Google: dezelfde bedrijven?** Nee. Alleen Canvas komt in beide voor.

**Waarom die wel, en die niet:** Canvas wordt genoemd omdat de meeste studenten het al gebruiken en er veel over geschreven wordt. Mijn tool wordt niet genoemd, omdat er niets over te vinden is: alleen ik ken hem.

## Kan AI dit bedrijf vinden?

**Bedrijf:** De Boever Ramen en Deuren

| # | Criterium | Score en bewijs |
|---|---|---|
| 1 | Gestructureerde data | 0 · https://tomdeboever.be/nl/product/ramen/ geeft alleen `WebPage`. `Organization` en `WebSite` staan genest in de code, maar er is geen product-, prijs- of FAQ-data. |
| 2 | Leesbaar voor AI | 1 · De koppen zijn duidelijk ("Wat kosten nieuwe ramen?"), maar het antwoord op de eerste vraag ontbreekt: geen prijs, alleen percentages. Het adres staat in de footer, maar openingsuren en veelgestelde vragen ontbreken op de pagina. |
| 3 | Vermeldingen door anderen | 2 · Google Maps: ongeveer 4,7 gemiddeld op ±600 reviews over de vestigingen. Facebook en Trustlocal zijn positief. Klachten gaan over nazorg en onafgewerkt werk (Testaankoop). Geen onafhankelijke persvermeldingen gevonden. |
| 4 | Echt genoemd in AI-antwoorden | 3 · Run 1 Claude (nieuw gesprek, geen zoekopdrachten of bronnen zichtbaar): genoemd bij beide vragen, met de toonzaal in Wetteren. Let op: een vennootschap met bijna dezelfde naam in Wingene wordt ook genoemd. Google AI-modus: genoemd bij beide vragen, met adres en beoordeling, De Boever staat bovenaan bij "Wie plaatst ramen in Wetteren?". |
| 5 | Autoriteit | 2 · Op de site: "20 jaar ervaring", het Profel Expert-label (header en footer), de claim "100% eigen productie in België", een beoordeling van 4,8 met 907 reviews en zeven referenties. Geen harde cijfers zoals het aantal plaatsingen; de pagina "Kwaliteitslabels" is niet nagekeken. |
| 6 | Zoeken op de merknaam | 2 · Google: De Boever staat bovenaan. Claude: vindt een andere vennootschap met dezelfde naam in Wingene, met andere cijfers en een ander ondernemingsnummer. De groep in Erpe-Mere wordt niet genoemd. |

**Totaal:** 10/18 (marginaal: 7 tot 11)

**Tactiek:** Voeg op de pagina Ramen een prijsindicatie en gestructureerde data toe (`Product`, `Offer` en `FAQPage`), zodat een machine kan lezen wat het kost en wat het verkoopt.

## Mijn tool leest een bron

**Document:** de vakpagina van Advanced AI in business (Canvas), met de naam en het menu eruit gehaald. Ik koos deze pagina omdat mijn tool er echt mee moet werken. Die pagina staat niet in de repo, omdat de docent nog niet heeft toegestaan dat schoolmateriaal hier staat; de test heb ik lokaal gedaan.

**Score: 5 op 5**, met twee gevallen die ik zelf moet beoordelen. Bij B01 (inleverdatum) en B02 (naam van de opdracht) voegde de tool extra tekst uit het document toe: de 23:49 uit de titel, en de deadline in de naam. Dat staat letterlijk in het document, maar het was niet het enkelvoudige antwoord dat ik had verwacht.

**Geval waar het niet eenduidig was:** B01. Het document geeft twee tijden: 23:59 bij de regel "Inleverdatum" en 23:49 in de titel. Waarom denk ik dat de tool beide noemde? Omdat er bij "Inleverdatum" en in de titel twee verschillende tijden staan, en de tool beide letterlijk overneemt.
