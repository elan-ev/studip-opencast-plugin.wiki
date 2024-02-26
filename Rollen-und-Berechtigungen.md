In der Oberfläche werden verschiedene Rollenbegriffe verwendet.  
AnwenderInnen müssen verstehen 
- was sich hinter den jeweiligen Rollen verbirgt
- wann und wie sie gesetzt werden
- welche Implikationden das hat (wer darf was) 
- ob sie nachträglich geändert werden können
Wie diese Rollen oder Datenfelder in Opencast oder im Code bezeichnet, werden soll nicht Teil dieses Dokuments sein.    

# Explizite Rollen
  
### In der Oberfläche verwendete Rollenbezeichnungen für Videos:
### Autor/in
- Mehrfach Zurdnung möglich?
    - technisch möglich: ja/nein
    - aus Anwendersicht sinnvoll/erforderlich?
- wird verwendet:
   - in Tabellenansicht von Videos im Arbeitsplatz
   - in Tabellenansicht von Videos in Veranstaltung
- wird gesetzt:
   - (automatisch? manuell?) beim Upload eines Videos durch Nutzer*in: hochladender Stud.IP-Nutzer?
   - beim Aufzeichnen mit OC Studio: ??
   - bei automatischen Veranstaltungsaufzeichnungen: ??
   - bei Meetingaufzeichnungen: ??
- bearbeiten/ändern?
   - soll nachträglich geändert werden können: ja/nein?
   - durch wen?

### Besitzer/in
- Mehrfach Zuordnung möglich?
    - technisch möglich: ja/nein
    - aus Anwendersicht sinnvoll/erforderlich?
- wird verwendet:
   - in Tabellenansicht von Videos im Arbeitsplatz (Icon mit weiteren Rechteinformationen)
   - in Tabellenansicht von Videos in Veranstaltung (Icon mit weiteren Rechteinformationen)
- wird gesetzt:
   - (automatisch? manuell?) beim Upload eines Videos durch Nutzer*in: hochladender Stud.IP-Nutzer?
   - beim Aufzeichnen mit OC Studip: ??
   - bei automatischen Veranstaltungsaufzeichnungen: ??
   - bei Meetingaufzeichnungen: ??
- bearbeiten/ändern?
   - soll nachträglich geändert werden können: ja/nein?
   - durch wen?

### In der Oberfläche verwendete Rollenbezeichnungen für Playlisten:
### ???


# Implizite Rollen und Rechte
Fragen: 
- Gibt es die überhaupt?
- ergeben sich z.B. aus der Dozentenrolle in einer Veranstaltung irgendwelche Rechte in Bezug auf enthaltene Videos und Playlisten?

## Playlisten in Veranstaltungen
### Bisherige Berechtigungekonzepte in Stud.IP basieren im ALlgemeinen auf Rollen in Veranstaltungen
D.h. alle DozentInnen einer Veranstaltung haben identische Rechte in dieser Veranstaltung. Dies ist im Alltag auch sinnvoll, da eine gemeinsame Verantwortung für die Inhalte der Veranstaltung gegeben ist. Tutorenrechte werden explizit verwaltet. Vertretungen sollen (im Sinne des Konzeptes) üblicherweise dieselben Rechte haben wie Lehrende.  
Um Besitzrechte an Videos trotzdem zu berücksichtigen, wurde bei der Verwaltungen der Veranstaltungsinhalte der Fokus auf das Verwalten von Playlisten gelegt. Auf diese Weise kkönnen Videos z.B. auch von Nicht-Besitzern aus der Veranstaltung 'entfernt' werden, ohne dass diese gelöscht werden (wwas sinnvollerweise nur der/die Besitzer/in können sollte).


| Kursrolle | darf hochladen | darf aus Playlist entfernen | darf in andere Playlist verschieben | 
| -------- | -------- | -------- | -------- | 
| Dozent  | immer | alle V im Kurs | -------- | 
| Tutor   | immer? | Inhalt | -------- | 
| Vertretung | immer? | Inhalt | -------- | 
| Student | wenn Stud.IP Upload aktiviert | eigene? | -------- | 