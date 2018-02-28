## Exhibition

### Add/Update an exhibition

| Kurzbeschreibung: | Der Anwender kann Ausstellungen anlegen und seine Angaben später ändern.                                                                                                              |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priorität:        | 1    
| ID                | 101                                                                                                                                                                       |
| Anmerkung:        |                                                                                                                                                                              |
| Offene Punkte:    |                                                                                                                                                                              |
| Vorbedingung:     | Der Anwender ist Eingeloggt                                                                                                                               |
| Auslöser:         | Der Anwender klickt auf den Tab-Reiter "Startseite" oder "Gemälde > Ausstellungen". Anschließend klickt er auf den "+"-Button um eine neue Ausstellung anzulegen bzw. auf den Editieren-Button um Informationen einer bestehenden Ausstellung nachträglich anzupassen.                                                                                      |
| Nachbedingung:    | Die Liste der Ausstellungen wurde aktualisiert                                                                                                                                                                             |
| Normalablauf:     |  - Dem Anwender wird ein Dialog angezeigt, in dem er Namen und Beschreibung der Ausstellung angeben kann. Durch Klick auf den Bestätigungs-Button wird die Ausstellung angelegt. <br> - Dem Anwender wird ein Dialog angezeigt, in dem er Namen und Beschreibung ändern kann. Durch Klick auf den Bestätigungs-Button werden die Angaben übernommen. |
| Alternativablauf: |  Der Benutzer bricht den Editier/Anlegen-Dialog ab indem er auf den Abbrechen-Button klickt.                                                                                       |


### Delete an exhibition
### List all exhibitions

| Kurzbeschreibung: | Dem Anwender werden alle existierenden Ausstellungen angezeigt                                                                                                               |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priorität:        | 1                                                                                                                                                                            
| ID                | 102  
| Anmerkung:        |                                                                                                                                                                              |
| Offene Punkte:    |                                                                                                                                                                              |
| Vorbedingung:     | Es wurde mindestens eine Ausstellung angelegt                                                                                                                                |
| Auslöser:         | Der Anwender klickt auf den Tab-Reiter "Startseite" oder "Gemälde > Ausstellungen"                                                                                           |
| Nachbedingung:    |                                                                                                                                                                              |
| Normalablauf:     | Es werden alle Ausstellungen selektiert, die dem aktuellen Mandanten zugeordnet sind. Die Ausstellungen werden im Anschluss mit einem Gemälde aus der Ausstellung angezeigt. |
| Alternativablauf: | Wurden keine Ausstellungen angelegt, wird dem Anwender auch nichts angezeigt.                                                                                                |

## Pictures
### List all pictures

| Kurzbeschreibung: | Dem Anwender werden alle Bilder die zu einer Ausstellung hinzugefügt wurden angezeigt (keine Auswahl einer spezifischen Ausstellung)                                                                                                              |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priorität:        | 1                                                                                                                                                                            
| ID                | 201
| Anmerkung:        | Dem Anwender werden nur Bilder angezeigt, die einer Ausstellung hinzugefügt wurden, lose Gemälde sind nur im Backend zu sehen |                                                                                                                                                                             |
| Offene Punkte:    |                                                                                                                                                                              |
| Vorbedingung:     | Es wurde mindestens eine Ausstellung angelegt und dieser mindestens ein Bild hinzugefügt                                                                                                                               |
| Auslöser:         | Der Anwender klickt auf den Menüpunkt "Gemälde > Alle Gemälde"                                                                                           |
| Nachbedingung:    |                                                                                                                                                                              |
| Normalablauf:     | Es werden alle Gemälde des aktuellen Mandanten angezeigt. Es werden alle Bilder mit einem Vorschaubild gelistet, unabhängig davon in welcher Ausstellung sie sich befinden. |
| Alternativablauf: | Wenn kein Bild einer Ausstellung hinzugefügt wurde wird eine Meldung angezeigt ( "Die Ausstellung wird in Kürze veröffentlicht" ).                                                                                                |

### List all pictures of an exhibition

| Kurzbeschreibung: | Dem Anwender werden alle Bilder einer Ausstellung angezeigt                                                                                                               |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priorität:        | 1                                                                                                                                                                            
| ID                | 202  
| Anmerkung:        | Unterschied zu 'List all Pictures' use case besteht darin, dass ein bestimmte Ausstellung gewählt werden muss |                                                                                                                                                                             |
| Offene Punkte:    |                                                                                                                                                                              |
| Vorbedingung:     | Es wurde mindestens eine Ausstellung angelegt und dieser mindestens ein Bild hinzugefügt                                                                                                                               |
| Auslöser:         | Der Anwender klickt auf den Menüpunkt "Gemälde > Ausstellungen" und wählt auf der Seite eine Ausstellung mit klick auf den "Ausstellung anschauen" Button |                                                                                          |
| Nachbedingung:    |                                                                                                                                                                              |
| Normalablauf:     | Es werden alle Gemälde der gewählten Ausstellung angezeigt. Es werden alle Bilder mit einem Vorschaubild gelistet. |
| Alternativablauf: | Wenn einer Ausstellung kein Bild hinzugefügt wurde, wird diese nicht auf der Ausstellungsseite gelistet.                                                                                                |

### List all pictures using a specific tag

| Kurzbeschreibung: | Dem Anwender werden alle Bilder, denen ein bestimmtes Schlagwort zugeordnet ist angezeigt                                                                                                               |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priorität:        | 2                                                                                                                                                                            
| ID                | 203
| Anmerkung:        | Schlagwörter können beim editieren/erstellen von Gemälden gesetzt werden |                                                                                                                                                                             |
| Offene Punkte:    |                                                                                                                                                                              |
| Vorbedingung:     | Es wurde mindestens eine Ausstellung angelegt und dieser mindestens 2 Bilder mit unterschiedlichen Schlagwörtern hinzugefügt                                                                                                                               |
| Auslöser:         | Der Anwender klickt auf den Menüpunkt "Gemälde > Alle Gemälde". Wenn Schlagwörter hinzugefügt wurden, ist ein Kästchen zu sehen, in dem die Schlagwörter "fliegen". Wird ein Schlagwort angeklickt, wird eine Seite mit allen Bildern die dem Schlagwort zugeordnet sind angezeigt |                                                                                          |
| Nachbedingung:    |                                                                                                                                                                              |
| Normalablauf:     | Es werden alle Gemälde mit dem gewählten Schlagwort auf einer Seite angezeigt. Es werden alle Bilder mit einem Vorschaubild gelistet. |
| Alternativablauf: | Wenn keine Schlagwörter gesetzt wurden, wird das Kästchen mit den Schlagwörtern nicht auf der Seite "Alle Gemälde" angezeigt               

### Assign a picture to an exhibition

| Kurzbeschreibung: | Einer Ausstellung wird ein Gemälde hinzugefügt                                                                                                               |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priorität:        | 1                                                                                                                                                                            
| ID                | 204
| Anmerkung:        | Ein Bild kann gleichzeitig mehreren Ausstellungen zugeordnet werden |                                                                                                                                                                             |
| Offene Punkte:    |                                                                                                                                                                              |
| Vorbedingung:     | Es wurde eine Ausstellung im System hinzugefügt                                                                                                                               |
| Auslöser:         | Der Anwender loggt sich über *AppURL/backend* oder mit klick auf den Login Button auf der Startseite ein. Über den Menüpunkt "Backend" und dann über den Tab "Gemälde" wird ein loses oder bereits zugeordnetes Gemälde ausgewählt. Auf der "Bild bearbeiten" Seite können dem Gemälde, über das Ausstellungs Dropdown, eine oder mehrere Ausstellungen zugeordnet werden   |                                                                                          |
| Nachbedingung: | Das hinzugefügte Gemälde ist auf der Ausstellungsseite zu sehen  |                                                                                                                                                                              |
| Normalablauf:     | Nachdem für ein Gemälde eine Ausstellung hinzugefügt wurde, wird das Gemälde unter "Gemälde > Alle Gemälde" und auf der Ausstellungsseite angezeigt. |
| Alternativablauf: | Wenn kein Bild einer Ausstellung hinzugefügt wurde wird eine Meldung angezeigt ( "Die Ausstellung wird in Kürze veröffentlicht" )          

### Add a picture

| Kurzbeschreibung: | Hinzufügen eines Gemäldes                                                                                                         |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priorität:        | 1                                                                                                                                                                            
| ID                | 205  
| Anmerkung:        | Ein Gemälde kann per Drag n Drop als loses Gemälde hinzugefügt werden, oder über den Button "Neues Gemälde hinzufügen" auf *AppURL/pictures/create* Seite hochgeladen werden                                                                                                                                                                         |
| Offene Punkte:    |                                                                                                                                                                              |
| Vorbedingung:     | Der Anwender ist eingeloggt.  Wenn Bild über *AppURL/pictures/create* hinzugefügt wird muss zusätzlich eine Ausstellung existieren                                                                                                                            |
| Auslöser:         | Über den Menüpunkt "Backend" und dann über den Tab "Gemälde" wird die Gemäldeübersicht angezeigt. **Fall1**: Bilddatei wird per DragNDrop hochgeladen. **Fall2**: Über klick auf den Button "Neues Gemälde hinzufügen" wird auf der Seite *AppURL/pictures/create* mit dem Button "Datei auswählen" ein Bildatei über den FileSelector hochgeladen.
|    Nachbedingung: | Hinzugefügtes Gemälde ist als loses Gemälde (**Fall1**) oder in Ausstellung vorhanden (**Fall2**)  |                                                                                                                                                                              |
| Normalablauf:     | **Fall1**: Nachdem ein Gemälde per DragNDrop hochgeldaden wurde ist es im Backend als loses Gemälde vorhanden und kann einer Ausstellung hinzugefügt werden. **Fall2**:Nachdem für ein Gemälde hochgeladen und einer Ausstellung hinzugefügt wurde, wird es unter "Gemälde > Alle Gemälde" und auf der Ausstellungsseite angezeigt. |
| Alternativablauf: | 

### Update a picture 

| Kurzbeschreibung: | Ändern eines Gemäldes                                                                                                            |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Priorität:        | 2                                                                                                                                                                            
| ID                | 206
| Anmerkung:        |  |                                                                                                                                                                             |
| Offene Punkte:    |                                                                                                                                                                              |
| Vorbedingung:     | Der Anwender ist eingeloggt, es sind Gemälde im System vorhanden                                                                                                                             |
| Auslöser:         | Über den Menüpunkt "Backend" und dann über den Tab "Gemälde" wird die Gemäldeübersicht angezeigt. Mit klick auf das "Stift" Icon in der Zeile des Gemäldes kommt der Anwender auf die "Bild bearbeiten" Seite. Es können Titel, Schlagwörter, Ausstellungen, Material/Technik und beschreibung eines Gemäldes geändert werden. Mit klick auf "Speichern" werden die Änderungen des Anwenders übernommen   |                                                                                          |
| Nachbedingung: | Geändertes Gemälde wird mit geänderten Titel in Ausstellung und auf "Gemälde -> Alle Gemälde angezeigt".Sonstige geänderte Daten werden auf Detail Seite angezeigt, wenn Bild angeklickt wird. |                                                                                                                                                                              |
| Normalablauf:     | Nachdem ein Bild geändert wurde müssen auf allen Seiten die geänderten Daten aktualisiert sein ("Gemälde detail" Seite, Seite aller Ausstellungen, "Alle Gemälde" Seite ) |
| Alternativablauf: | 

## News
### Add news article
`todo`
### Remove news article
`todo`

## User
### Login
`todo`
### Logout
`todo`