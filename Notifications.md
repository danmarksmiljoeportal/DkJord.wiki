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

Notifikationstype: Kommune informeres om anmeldelse der ikke er afsluttet indenfor 35 dage
MessageType=3
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma endnu ikke er færdiggjort indenfor 35 dage.
Trigger algorithm:  
Besked:
Sendes til: Kommunen

Notifikationstype: Bekæmpelsesfirma informeres om anmeldelse der ikke er afsluttet indenfor 50 dage
MessageType=4
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma endnu ikke er færdiggjort indenfor 50 dage.
Trigger algorithm:  
Besked:
Sendes til: Privat rottebekæmper eller bekæmpelsesfirma (påmindelse)

Notifikationstype: Kommune informeres om anmeldelse der ikke er afsluttet indenfor 50 dage
MessageType=5
Trigger: Når en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma endnu ikke er færdiggjort indenfor 50 dage.
Trigger algorithm:  
Besked:
Sendes til: Kommunen

Notifikationstype: Anmeldelse blev startet med en gift hvis styrke hverken er "svag" eller "andet"
MessageType=6
Trigger: Når der på en rotteanmeldelse tilhørende privat rottebekæmper eller bekæmpelsesfirma ikke startes ud med en svag eller "andet" gift.
Trigger algorithm:  
Besked:
Sendes til: Kommunen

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