# Doel en overzicht
De incassopagina is bedoeld om automatische incassobestanden aan te maken om aan de bank aan te bieden

<img width="812" height="495" alt="image" src="https://github.com/user-attachments/assets/6e3dba8c-83ca-46c0-8c72-893e3246d91e" />

# Proces
Elke maand worden alle sponsorbedragen op basis van lopende sponsorcontracten automatisch geincasseerd. Bij het aanmaken van een nieuwe incasso-opdracht geeft u een incassodatum op, en vervolgens worden de incasso's van alle lopende sponsorcontracten met automatische incasso getoond. U kunt deze bewaren (knop ... linksboven) en er een bijbehorend incassobestand (xml) mee laten genereren (knop linksboven). Dit bestand kan in de bankomgeving kan worden geüpload. Tegelijkertijd maakt SPAS journaalposten aan voor de boekhouding.

Het is ook mogelijk eerder aangemaakte incasso-opdrachten te bekijken en te verwijderen, zolang deze nog niet definitief in de boekhouding zijn verwerkt. 

# Functies
## Aanmaken nieuwe incasso's: 
<img width="225" height="205" alt="image" src="https://github.com/user-attachments/assets/a2b70229-9bc1-436e-b225-a6d49964f635" />

* Rekening: de bankrekening van waaruit de automatische incasso is uitgevoerd. Alleen rekeningen waar de incassant-id en BIC is ingevoerd in Basisadministratie->Bankrekening worden getoond
* Incasso: hier kunt u een bestaande incasso openen, indien aanwezig, of een nieuwe incasso aanmaken. Als u deze optie selecteert wordt u gevraagd om incassodatum op te geven:
<img width="204" height="278" alt="image" src="https://github.com/user-attachments/assets/9e02f791-4616-4730-ba55-782f1cdda134" />

De datum is standaard precies één maand na de vorige incasso, maar kan aangepast worden. 
Na selectie worden de incassodatum geladen:

<img width="806" height="484" alt="image" src="https://github.com/user-attachments/assets/d24d81fa-6742-4a79-a3b3-73ac9c6ddf31" />

Aan de rechterkant worden de incasso's geladen, zoals deze verwerkt geen worden in het incassobestand (xml). 
* Jobnaam: elke incasso krijgt een unieke naam gebaseerd op de datum, die op het bankafschrift getoond wordt en in de administratie herkenbaar is.
* Toon: standaard worden de incasso-opdrachten getoond zoals deze aan de bank worden aangeboden. Maar u kunt ook de onderliggende journaalposten bekijken, met de herkomst en bestemming van elk bedrag.
* Totalen: tabel met de totalen en aantallen per type doel, en het totale bedrag dat geïncasseerd gaat worden


## Aanmaken bestaande incasso's

Bij het aanmaken van incasso's kunnen een aantal dingen fout gaan. In de tabel met controles staan een vijftal controle-getallen die kunnen helpen bij het identificeren en oplossen van problemen.
* Nieuw / Gestopt deze maand: laat zien hoeveel wijzigingen er zijn ten opzichte van de vorige maand. Door op de knop "Toon details verschillen" is te zien wie precies erbij gekomen of gestopt is
* Afwezig in journaal (alleen bestaande contracten), afwezig in contract, afwijkend bedrag: als er in de basisadministratie contracten gewijzigd zijn met terugwerkende kracht ontstaat een mismatch met de journaalboekingen en is de administratie niet meer sluitend. Als hier sprake van is kunt u via de knop "Toon details verschillen" de verschillen zien.

Tenslotte is het mogelijk een xml-bestand in te laden, mocht deze afwijken van de journaalposten. Door deze naar Excel te exporteren kunt u verschillen detecteren.

