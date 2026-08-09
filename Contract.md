Een `contract` is een afspraak tussen één sponsor (`relatie`) en één gesponsorde (`doel`) met een altijd een ingangsdatum en soms een einddatum. Er kan een toelichting bij geregistreerd worden, en een vinkje als er sprake is van automatische incasso. 

Een contract krijgt een nieuwe versie als er een bedrag of de incassowijze verandert. Dan wordt de oorspronkelijke versie afgesloten met een einddatum; één dag vóór de ingangsdatum van de nieuwe versie. Toelichting (description) kan altijd aangepast worden en leidt nooit tot een nieuwe versie.

Een ingangsdatum (alleen aanpasbaar bij nieuwe contracten) kan nooit in het verleden liggen, en een eenmaal beëindigd contract kan niet heropend worden. Afgesloten contracten blijven in de database, totdat ze via een admin-functie verwijderd worden. 

Versies moeten altijd op elkaar aansluiten. Als van een contract een nieuwe versie in de toekomst bestaat kan het actuele contract niet aangepast worden (m.u.v. toelichting). De betreffende invoervelden zijn dan geblokkeerd. Wel kan een gebruiker de toekomstige versie van een contract verwijderen, waarna de actuele versie wel weer aanpasbaar wordt.



