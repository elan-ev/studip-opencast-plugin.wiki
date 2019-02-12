# Rollen beim Opencast-Server zufügen

## ACL Aufbau
Beispielrolle: 'test_Learner', mit 'read = true' wird zu : 
```xml
<ace><role>test_Learner</role><action>read</action><allow>true</allow></ace>
```
Und im Gesamtpaket als POST-Body dann zu:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?><acl xmlns="http://org.opencastproject.security">
<ace><role>test_Learner</role><action>read</action><allow>true</allow></ace></acl>
```

**Wichtig:** Bei der so neu definierten AccessControlList muss mindestens ein Benutzer mit Schreib- und Leserechten existieren! Sollte das der Admin sein:
```xml
<ace><role>ROLE_ADMIN</role><action>read</action><allow>true</allow></ace>
<ace><role>ROLE_ADMIN</role><action>write</action><allow>true</allow></ace>
```

**Vollständige Test-ACL:**
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?><acl xmlns="http://org.opencastproject.security"><ace><role>test_Learner</role><action>read</action><allow>true</allow></ace><ace><role>ROLE_ADMIN</role><action>read</action><allow>true</allow></ace><ace><role>ROLE_ADMIN</role><action>write</action><allow>true</allow></ace></acl>
```

## ACL anlegen
Pfad in der API: _'acl-manager/acl' (POST:name;acl)_

Benötigt Name und XML-ACL (siehe oben). Nimmt man das obige Beispiel, und wählt als Namen 'test_001_series_acl', ergibt das folgende Antwort vom Opencast-Server:
```json
Status: 200 (OK)

{
  "organizationId": "mh_default_org",
  "name": "test_001_series_acl",
  "id": 7951,
  "acl": {
    "ace": [
      {
        "allow": true,
        "role": "test_Learner",
        "action": "read"
      },
      {
        "allow": true,
        "role": "ROLE_ADMIN",
        "action": "read"
      },
      {
        "allow": true,
        "role": "ROLE_ADMIN",
        "action": "write"
      }
    ]
  }
}
```

## ACL an eine Serie/Episode hängen
### Direkt ändern:
Pfad in der API: _'acl-manager/apply/episode/{episodeId}' (POST:aclId;override=true)_ oder _'acl-manager/apply/series/{seriesId}' (POST:aclId;override=true)_

### Zeitverzögert ändern:
Pfad in der API: _'acl-manager/episode/{episodeId}' (POST:managedAclId;applicationDate)_ oder _'acl-manager/series/{seriesId}' (POST:managedAclId;applicationDate)_
