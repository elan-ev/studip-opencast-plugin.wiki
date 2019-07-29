# Testplan

## Administration

* Einrichten der Verbindung zu Opencast (System -> Opencast Einstellungen)
* Opencast Ressourcen
  * Werden die Workflows angezeigt?
  * Können Capture Agents Workflows zugeordnet werden?
  * Festlegen eines Standardworkflows - wird dieser auch für die einzelnen VAs übernommen?


## Cronjobs

Es gibt drei Cronjobs
* Opencast - "Scheduled-Events-Refresh"
  * Diese Cronjob sorgt dafür, dass Änderungen an Termine / Zeiten auch nach Opencast übertragen werden.
* Opencast - "Serien-Refresh"
  * Dieser Cronjob aktualisiert die Liste der Aufzeichnungen in den einzelnen Kursen.
* Opencast - "Reupload"
  * Dieser Cronjob kümmert sich darum, dass fehlgeschlagene Medienuploads - falls möglich - fortgesetzt werden.


* Sind die Cronjobs korrekt eingetragen?
* Arbeiten die Cronjobs korrekt?


## Aufzeichnungen planen

* Kann für einen Termin eine Aufzeichnung geplant werden?
* Kann eine Planung wieder gelöscht werden?
* Kann eine Planung bei aktualisiertem Termin aktualisiert werden?
* Wird jeweils der Status korrekt und verständlich abgebildet?
* Funktionieren die Aktionen sowohl bei einem einzelnen Termin als auch als Bulk-Operation über die Select-Box?


## Aufzeichungen

* Medien hochladen
  * Klappt das Hochladen von Mediendatein größer als 20 MB?
  * Klappt das Hochladen von Mediendatein kleiner als 5 MB?
  * Werden die hochgeladenen Medien korrekt angezeigt?
  * Werden Umlaute korrekt übertragen?


* Sichtbarkeitseinstellungen
  * Klappt das Umschalten der einzelnen Sichtbarkeiten? (Jedes Sichtbarkeitsumschalten wirft einen Workflow in Opencast an!)


* Kann mit einer vorhandenen Serie verknüpft werden?
* Kann eine neue Serie angelegt werden?
* Reiter verbergen - Klappt das?
* Kann ein kursspezifischer Workflow eingestellt werden und wird dieser dann auch tatsächlich auf neue Medienuploads angewendet?
* Episodenliste aktualisieren
* Funktioniert die Darstellung im Browser sowie auf einem Mobilgerät?
