# Userstories/Aktuelle Nutzungsszenarien die für die Uni Osnabrück wichtig sind

[01 Vorlesungsaufzeichnung](#01_Vorlesungsaufzeichnung)  
[02 Inhalte aus früheren Veranstaltungen mitnehmen](#02_Inhalte_aus_Veranstaltungen_mitnehmen)  
[03 Neue Inhalte anlegen](#03_Neue_Inhalte_anlegen)  
[04 Playlisten in Veranstaltung verwalten](#04_Playlisten_in_Veranstaltung_verwalten)  
[05 Videoaktionen direkt am Video (im Kontekt der Playlist einer Veranstaltung)](#05_Videoaktionen_direkt_am_Video)  
[06 Courseware Anbindung mit Opencast Block](#06_Courseware_Anbindung)

## 01_Vorlesungsaufzeichnung
1. neue Aufzeichnung planen  
    *(Szenario: ich beginne das Semester wie immer mit der Planung der Veranstaltungsaufzeichnung und alles andere insteressiert mich nicht)*
    
    1. OC Reiter aktivieren
    2. ich werde aufgefordert meine erste Playliste zu benennen oder direkt eine bestehende Playliste zu kopieren und lege mir eine Playliste an
    3. für gewünschte Termine aktiviere ich die Aufzeichnung

___
2. bereits geplante Aufzeichnungen migrieren  
*(Szenario: ich hab schon vor dem Update Aufzeichnungen geplant  und schaue vor Semesterstart gar nicht mehr ins Plugin)*
    1. Planung migrieren?
___

3. Aufzeichnung ist erfolgt  
*(Szenario: ich gehe davon aus, dass irgendwas aufgezeichnet wurde, sehe aber im System nicht sofort die Aufzeichnung und frage mich was los ist)*
    * aufgezeichnete Sitzungen landen automatisch in Liste
        * keine Liste da: Liste mit Namen *Veranstaltungsaufzeichnungen* wird angelegt
        * leere Liste vorhanden: dort hinein
        * mehrere Listen vorhanden? (Aktuell gibt es immer eine 'Hauptliste')
        * Liste vorhanden die aus anderer VA kopiert wurde? (Das wäre dann vermutlich die Hauptliste, sollte die genutzt werden?)


## 02_Inhalte_aus_Veranstaltungen_mitnehmen  
[#797](https://github.com/elan-ev/studip-opencast-plugin/issues/797) playlist aus VA oder Arbeitsplatz in meine VA holen (Suche)  
[#794](https://github.com/elan-ev/studip-opencast-plugin/issues/794) (pl verlinkung inkonsistent): kann zu?  
[#893](https://github.com/elan-ev/studip-opencast-plugin/issues/893) playlist copy (anstelle verknüpfung) closes #886  
1. Playliste (bisher Serie) kopieren  
*(Szenario: ich hab im vorletzten Semester aufgezeichnet und will die Aufzeichnungen in der aktuellen Veranstaltung verwenden)*
    * OC Reiter aktivieren
    * Bei der initalen Aufforderung(???) wähle ich 'aus Veranstaltung kopieren'
    * ich erhalte einen Suchdialog in welchem ich nach Veranstaltungstitel suchen kann 

## 03_Neue_Inhalte_anlegen
1. in neuen Veranstaltungen  
    * OC Reiter aktivieren
    a (erste Playliste) Bei der initalen Aufforderung(?) ggf. erstmal Liste anlegen
    b von PC in Playliste Video hochladen
    c in Playliste mit OC Studio aufzeichnen
2. in bestehenden Veranstaltungen (z.B. Semesterübergreifend)
    a schon vorhandene Serie wurde in Playliste mit Titel (???) migriert
    b vorhandene CoursewareVideos wurden in Playliste mit Titel 'Courseware Videos'(???) migriert


## 04_Playlisten_in_Veranstaltung_verwalten  
*(Szenario: Lehrende einer Veranstaltung müssen die Möglichkeit haben die Playlisten der Veranstaltung zu verwalten)*
1. Umbenennen
    * jede Playliste kann beliebig umbenannt werden
2. sortieren
    * die Reihenfolge der Playlists kann geändert werden (TODO fehlt noch das Konzept)
3. löschen
    * jede Playliste kann beliebig gelöscht werden
4. Sichtbar/unsichtbar schalten
    * jede Playliste kann vor Studierenden verborgen werden
5. Studierendenupload ermöglichen
    * jede Playliste kann für den Upload von Studierenden freigegeben werden
    
## 05_Videoaktionen_direkt_am_Video  
 (im Kontekt der Playlist einer Veranstaltung)
1. schneiden
2. herunterladen
3. veröffentlichen (TODO ist das in der neuen Version in gleicher Form möglich wie bisher und falls nicht, wie wird das migriert)
4. Untertitel hinzufügen [#355](https://github.com/elan-ev/studip-opencast-plugin/issues/355) (TODO klären wie stark wird das schon genutzt?)

## 06_Courseware_Anbindung  
1. Opencast Video in Courseware einbinden
    * aus Playliste der Veranstaltung
    * (aus meinem Arbeitsplatz -> für uns derzeit keine Priorität)
    * (aus anderen Veranstaltungen -> für uns derzeit keine Priorität)
2. Courseware kopieren  
*(Szenario: ich hab im vorletzten Semester eine Courseware erstellt und will diese in der aktuellen Veranstaltung verwenden)*
    * CW Reiter aktivieren  
    * Courseware Inhalt aus früherer Veranstaltung kopieren 