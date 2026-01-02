# Doel en overzicht
De incassopagina is bedoeld om automatische incassobestanden aan te maken om aan de bank aan te bieden

<img width="839" height="497" alt="image" src="https://github.com/user-attachments/assets/23a15796-a1eb-404b-ad95-794528bee575" />

# Proces
Elke maand worden alle sponsorbedragen op basis van lopende sponsorcontracten automatisch geincasseerd. Bij het aanmaken van een nieuwe incasso-opdracht geeft u een incassodatum op, en vervolgens worden de incasso's van alle lopende sponsorcontracten met automatische incasso getoond. U kunt deze bewaren (<img width="17" height="17" alt="image" src="https://github.com/user-attachments/assets/b77e6341-d52a-4129-ba28-5057adf1b118" />) en er een bijbehorend incassobestand (xml) mee laten genereren (<img width="22" height="20" alt="image" src="https://github.com/user-attachments/assets/c7bf4c91-98df-40f0-8360-a03566e704cd" />). Dit bestand kan in de bankomgeving kan worden geüpload. Tegelijkertijd maakt SPAS journaalposten aan voor de boekhouding. Het is te allen tijde mogelijk de gegevens te exporteren naar Excel (
<img width="16" height="14" alt="image" src="https://github.com/user-attachments/assets/35759cfe-0cd1-4a86-af75-7d91a2b265b5" />
). 

Het is ook mogelijk eerder aangemaakte incasso-opdrachten te bekijken en te verwijderen, zolang deze nog niet definitief in de boekhouding zijn verwerkt. 

# Functies
## Aanmaken nieuwe incasso's: 
<img width="234" height="301" alt="image" src="https://github.com/user-attachments/assets/3e0b2e7d-891e-4ffb-a41c-87a6249c372f" />

* **Rekening**: de bankrekening van waaruit de automatische incasso is uitgevoerd. Alleen rekeningen waar de incassant-id en BIC is ingevoerd in Basisadministratie->Bankrekening worden getoond
* **Incasso**: hier kunt u een bestaande incasso openen, indien aanwezig, of een nieuwe incasso aanmaken. Als u deze optie selecteert wordt u gevraagd om incassodatum op te geven:
<img width="225" height="279" alt="image" src="https://github.com/user-attachments/assets/aed6c656-5bf6-4b63-b60a-5275be398411" />

De datum is standaard precies één maand na de vorige incasso, maar kan aangepast worden. 
Na selectie worden de incassodatum geladen:

<img width="237" height="488" alt="image" src="https://github.com/user-attachments/assets/866d691e-c77e-4194-b2a3-bf82d5ba8ac0" />

Aan de rechterkant worden de incasso's geladen, zoals deze verwerkt geen worden in het incassobestand (xml). 
* **Jobnaam**: elke incasso krijgt een unieke naam gebaseerd op de datum, die op het bankafschrift getoond wordt en in de administratie herkenbaar is.
* **Toon**: standaard worden de incasso-opdrachten getoond zoals deze aan de bank worden aangeboden. Maar u kunt ook de onderliggende journaalposten bekijken, met de herkomst en bestemming van elk bedrag.
* **Totalen**: tabel met de totalen en aantallen per type doel, en het totale bedrag dat geïncasseerd gaat worden

Bij het aanmaken van incasso's kunnen een aantal dingen fout gaan. In de tabel met controles staan een vijftal controle-getallen die kunnen helpen bij het identificeren en oplossen van problemen.
* **Nieuw deze maand**: laat zien hoeveel nieuwe incasso's er zijn bijgekomen ten opzichte van de vorige maand.
* **Gestopt deze maand**: toont welke incasso's sinds vorige maand gestopt zijn 
Middels de knop <img width="146" height="30" alt="image" src="https://github.com/user-attachments/assets/df35dd5d-3ab3-4cd3-9542-d9f50152cf00" /> is te zien welke incasso erprecies bij gekomen of gestopt zijn.


Tenslotte is het mogelijk een xml-bestand in te laden, mocht deze afwijken van de journaalposten. Door deze naar Excel te exporteren kunt u verschillen detecteren.

## Controleren bestaande incasso's
Als een incasso eenmaal is opgeslagen en/of uitgeprint krijgt deze de <img width="94" height="20" alt="image" src="https://github.com/user-attachments/assets/2857b039-0394-40f6-90d7-e42437a25200" />
Het is niet mogelijk iets aan te passen, maar de incasso kan wel gecontroleerd worden. Dit is bijvoorbeeld nodig als er in de tussentijd in het contract wijzigingen hebben plaatsgevonden. Dit wordt ondersteund via een aantal automatische controles:
<img width="219" height="187" alt="image" src="https://github.com/user-attachments/assets/535d4122-44e3-4f04-973b-179ac13d4742" />

De mismatch wordt rood/vet gemarkeerd, welke incasso niet kloppen zijn zichtbaar in 
<img width="146" height="30" alt="image" src="https://github.com/user-attachments/assets/c4c25588-0119-4562-89c5-c1fe70111f9b" />.

Als het berekende bedrag op basis van de contracten niet overeenkomt met wat eerder opgeslagen is en waarvoor een xml-bestand is gegenereerd worden de verschillen geïnventariseerd zodat de mismatch kan worden opgelost.


## Verwijderen bestaande incasso's
Bestaande incasso's met 
<img width="85" height="13" alt="image" src="https://github.com/user-attachments/assets/c4e5553a-9d00-4ea3-8fcb-c6d7e814d0d0" />
 kunnen verwijderd worden via 
<img width="15" height="17" alt="image" src="https://github.com/user-attachments/assets/e820cc3d-4774-4b73-9757-dc22e3b5070f" />. Hierna kan een vervangende incasso worden aangemaakt op basis van de actuele contractgegevens. 
Dit kan alleen als de incasso nog niet door de bank verwerkt is. Is dat wel het geval dan krijgt de incasso de 
<img width="110" height="17" alt="image" src="https://github.com/user-attachments/assets/acfeb584-2963-49ba-8e01-837f3bd7bb4c" />. In dat geval kan de incasso alleen nog maar geanalyseerd worden. Eventuele problemen moeten via beheer worden opgelost. 

## Inzien van xml's 
Om het vergelijken van het eindproduct, de xml, met SPAS makkelijker te maken is het nu ook mogelijk deze in te laden in de SPAS-tabel (de omgekeerde richting dus) via de knop <img width="146" height="26" alt="image" src="https://github.com/user-attachments/assets/af094bc3-0f96-4ebc-9451-e3cd4771ccd5" />. Er is (nog) geen logica geïmplementeerd om eventuele verschillen te identificeren (zoals wel het geval is tussen berekende en opgeslagen incasso's binnen SPAS). Wel kan deze nu via de Excel-knop geexporteerd worden


