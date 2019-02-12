## Rollen beim Opencast-Server zufügen
Beispielrolle: 'test_Learner', mit 'read = true':

wird zu : 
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
<?xml version="1.0" encoding="UTF-8" standalone="yes"?><acl xmlns="http://org.opencastproject.security">
<ace><role>test_Learner</role><action>read</action><allow>true</allow></ace><ace><role>ROLE_ADMIN</role><action>read</action><allow>true</allow></ace><ace><role>ROLE_ADMIN</role><action>write</action><allow>true</allow></ace></acl>
```