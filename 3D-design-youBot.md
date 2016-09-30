**_Hieronder wordt kort puntsgewijs beschreven waarom keuzes zijn gemaakt bij het aanpassen van de standaard aangeleverde KUKA youBot._**

* VERPLAATSEN ARM TOV YOUBOT

Een eis is dat de KUKA arm objecten verticaal kan oppakken buiten het frame van de youBot op een hoogte van 15cm. De arm kan dit echter op de originele positie maar net (~2cm buiten youBot). Daarom is er voor gekozen om de KUKA arm door middel van een plaat te gaan verplaatsen naar een andere positie tov de youBot. Hierbij is gekozen om de originele plaat welke geleverd kan worden bij KUKA over te tekenen en aan te passen. Hierbij wordt de arm gemonteerd boven een wiel van de youBot, waardoor er 270 graden buiten de robot objecten gepakt kunnen worden. De overige ruimte van de plaat wordt gebruikt om een grafische kaart (Jetson TX1), noodstop en aflegplaat te monteren.

Er is gekozen om de grafische kaart achter op de BasePlate te monteren zo ver mogelijk buiten het bereik van de KUKA arm. 

Tijdens de wedstrijd van robocup@work moeten verschillende objecten verplaats worden op het parcours. Daarbij mogen objecten tijdelijk op de robot geplaatst worden. Er is gekozen om een aflegplaat over de grafische kaart te monteren waardoor er optimaal gebruik gemaakt kan worden van de oppervlakte van de youBot. Hierbij is een hoogte van 60mm aangehouden om voldoende air flow voor de grafische kaart te houden. Achter in de aflegplaat is een uitsparing gemaakt voor de WiFi antenne van de grafische kaart om storing te voorkomen. De noodstop is onder de aflegplaat gemonteerd waarbij deze het minst in de weg zit om objecten weg te leggen. De drukknop van de noodstop komt door de aflegplaat waardoor deze altijd binnen handbereik is.


* PLAATS MONTEREN LASERS:

De door het lectoraat aangeleverde laser (2x Hokuyo ubg-04lx-f01, scan hoek 240 graden) moet worden gebruikt bij het maken van een map. Deze moet op een hoogte <15cm scannen. Er moet ook een optie zijn om later een andere laser van het type Hokuyo URG-04LX-UG01 te monteren.

Er is onderzocht waar andere robots bij robocup@work hun lasers bevestigd hebben. De bekeken robots hebben hun laser voor en achter op de robot zitten, buiten hun frame. Hierdoor kan er alleen voor en achter de robot gekeken worden, en niet naast de robot. Ook is het mogelijk dat de laser beschadigd bij een aanvaring met een object (muur ed). 

De 2 aangeleverde lasers zijn met een zelf ontworpen beugel diagonaal tov elkaar boven een wiel geplaatst. Door de lasers ondersteboven te plaatsen kan er onder de 15cm gemeten worden. Er zijn uitsparingen gemaakt in de BasePlate waardoor de laser binnen het frame van de youBot valt. In de beugels zijn slobgaten verwerkt waardoor de laser in hoogte te verstellen is. hierdoor kan er gebruik worden gemaakt van de maximale kijkhoek van de laser. Om ook eventueel de andere voorgeschreven laser te kunnen gebruiken in daarvoor een 2e beugel ontworpen welke op de zelfde plaats gemonteerd kan worden.

Voor een afbeelding van het ontwerp zie [homepage wiki](https://github.com/FactoryOfTheFuture/youBot/wiki).
