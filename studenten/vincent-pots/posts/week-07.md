# Week 7: Mijn skill vindt deadlines, en Claude kan mijn agenda zien

## Mijn skill
Ik moest bij elke vakpagina zelf zoeken naar mijn opdrachten en deadlines. Mijn skill `/opdrachten` haalt die uit de tekst van een vakpagina en zet ze in een lijst. Van de 3 tests was het 3 keer goed: een pagina met één opdracht, een pagina met negen opdrachten en datums zonder jaar, en een pagina zonder opdrachten.

## Mijn connector
Google Agenda, in de desktop-app van Claude.
- Ik vroeg: "Wat staat er morgen in mijn agenda?" Antwoord: leeg. Dat klopte.
- Ik vroeg: "wat staat er dinsdag in mijn agenda?" Antwoord: één afspraak, examen financieel, van 8.30 tot 9.30 uur. Dat klopte.
- Nuttig: voor een concrete vraag met een datum. Het antwoord over dinsdag klopte, en ook de lege dag klopte.

## Build, Connect, Buy

| | Voor mijn bedrijf | Wat zit er vast? |
|---|---|---|
| **Build** | Een skill die uit de werkbonnen van de dag een lijst maakt, gesorteerd per vakje. | Weinig: het bestand is van mij. Het fysieke deel, de bonnen in de vakjes steken, neemt de skill niet over. |
| **Connect** | Google Agenda koppelen, zodat Claude de dagplanning kan zien. | De koppeling is een open standaard, maar mijn gegevens blijven bij Google. |
| **Buy** | ClickMaint: $42 of $35 per gebruiker per maand (bron: clickmaint.com/pricing, datum van de prijs onbekend). Salesforce Field Service: $175 per gebruiker per maand, jaarcontract (datum onbekend). Glitter: geen publieke prijs. | Mijn gegevens en werkwijze zitten dan in hun systeem. |

**Mijn advies:** Build. De prijzen zijn onzeker, en een skill kost niets extra en blijft van mij. De skill neemt het fysieke werk niet over, dus dat blijft.
**Wat me van mening doet veranderen:** als ClickMaint een prijs bevestigt die mijn bedrijf kan betalen, en de werkbonnen per vakje kan sorteren. Of als mijn skill de lijst niet goed maakt bij echte werkbonnen.
