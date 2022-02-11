**Notifikationstype: Kommune informeres om afsluttet anmeldelse**<br>
MessageType=1<br>
Trigger: Når en privat rottebekæmper afslutter en rotteanmeldelse.<br>
Trigger algorithm: <br>
Besked: Bekæmper fra {firma} har afsluttet en rotteanmeldelse<br>
Sendes til: Kommunen<br>

**Notifikationstype: Bekæmpelsesfirma informeres om anmeldelse der ikke er afsluttet indenfor 35 dage**<br>
MessageType=2<br>
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma endnu ikke er færdiggjort indenfor 35 dage.<br>
Trigger algorithm:<br>
Besked:<br>
Sendes til: Privat rottebekæmper eller bekæmpelsesfirma (påmindelse)<br>

**Notifikationstype: Kommune informeres om anmeldelse der ikke er afsluttet indenfor 35 dage**<br>
MessageType=3<br>
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma endnu ikke er færdiggjort indenfor 35 dage.<br>
Trigger algorithm:<br>
Besked: <br>
Sendes til: Kommunen<br>

**Notifikationstype: Bekæmpelsesfirma informeres om anmeldelse der ikke er afsluttet indenfor 50 dage**<br>
MessageType=4<br>
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma endnu ikke er færdiggjort indenfor 50 dage.<br>
Trigger algorithm:<br>
Besked:<br>
Sendes til: Privat rottebekæmper eller bekæmpelsesfirma (påmindelse)<br>

**Notifikationstype: Kommune informeres om anmeldelse der ikke er afsluttet indenfor 50 dage**<br>
MessageType=5<br>
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma endnu ikke er færdiggjort indenfor 50 dage.<br>
Trigger algorithm:<br>
Besked:<br>
Sendes til: Kommunen<br>

**Notifikationstype: Anmeldelse blev startet med en gift hvis styrke hverken er "svag" eller "andet"**<br>
MessageType=6<br>
Trigger: Når der på en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma ikke startes ud med en svag eller "andet" gift.<br>
Trigger algorithm:<br>
> Rotteanmeldelse is created/updated WHERE
> 1) It is created by a Bekæmpelsesfirma/privat bekæmper (BF) AND
> 2) At least one related RotteanmeldelseGiftAnvendelse object AND
> 3) All the RotteanmeldelseGiftAnvendelse object related with lowest Date have Styrke NOT IN (0,3) (_i.e "Andet" or "Svag_) AND
> 4) A messageType=6 notification does not exist already for the Rotteanmeldelse

Besked: Bekæmper fra {firma} ikke startet med en svag gift<br>
Sendes til: Kommunen<br>

Notifikationstype: Ny anmeldelse 
MessageType=
Trigger: Når en privat rottebekæmper eller bekæmpelsesfirma opretter en ny rotteanmeldelse.
Trigger algorithm:  
Besked:
Sendes til: Kommunen

Notifikationstype: GiftTypeChange
MessageType=
Trigger: Når der skiftes til brug af en ny type gift på den samme rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma.
Trigger algorithm:  
Besked: 
Sendes til: Kommunen

Notifikationstype: GiftUsageBeyondMinMax
MessageType=
Trigger: Når der benyttes mere eller mindre gift end de grænseværdier der er sat i rottehullet på en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma.
Trigger algorithm:  
Besked:
Sendes til: Kommunen

Notifikationstype: ParentRAActionToKommune
MessageType=
Trigger: Når en privat rottebekæmper vil overdrage en rotteanmeldelse til kommunen.
Trigger algorithm:  
Besked:
Sendes til: Kommunen

Notifikationstype: ParentRAActionToR1
MessageType=
Trigger: Når en privat rottebekæmper vil overdrage en rotteanmeldelse til et bekæmpelsesfirma.
Trigger algorithm:  
Besked:
Sendes til: Bekæmpelsesfirma

Notifikationstype: RAAarsag
MessageType=
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma får sat en årsag til rotteanmeldelse som i administrationssiderne i rottehullet er markeret med et hak i “notifikation”. Det vil sige en årsag som menes interessant for kommunen.
Trigger algorithm:  
Besked:
Sendes til: Kommunen

Notifikationstype: RAOpfoelgning
MessageType=
Trigger: Det er muligt for privat rottebekæmper og bekæmpelsesfirma at blive notificeret af systemet før en opfølgningsdato. Bruger kan selv sætte antal dages varsel. Når denne varselsperiode indtræffer, så sendes notifikation.
Trigger algorithm:  
Besked:
Sendes til: Privat rottebekæmper og bekæmpelsesfirma

Notifikationstype: NoRotteanmeldelse14Days
MessageType= 
Trigger: Hvis kommunen ikke har oprettet nogen ny rotteanmeldelse i 14 dage, så sendes en advarsel om at systemet muligvis er nede.
Trigger algorithm:  
Besked: 
Sendes til: Kommunen