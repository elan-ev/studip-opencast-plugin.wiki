## Rollen beim Opencast-Server zufügen
Beispielrolle: 'test_Learner', mit 'read = true':

wird zu : ```<ace><role>test_Learner</role><action>read</action><allow>true</allow></ace>```
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?><acl xmlns="http://org.opencastproject.security">
<ace><role>test_Learner</role><action>read</action><allow>true</allow></ace></acl>
```
### Serien:
```Method / Path: 	POST /{seriesID:.+}/accesscontrol ```
### Episoden:
```Method / Path: 	POST /{seriesID:.+}/accesscontrol ``` 