[DE: Wenn der Präfektur und/oder Nahe Chat weg ist](#punkt-3)
[Springe zu Punkt 3](#punkt-3)
## [DE: Wenn der Präfektur und/oder Nahe Chat weg ist] (#DE)

**Fehler Bild:**

- im Chatfenster vor der Eingabe könnt Ihr normalerweise auf Präfektur oder Nahe wechseln … wenn das nicht geht
- im Chatfenster vor der Eingabe „Verbinde“ steht
- wenn die in der Log oder in der Liveausgabe des SceneServers

  `USGChatSubsystem:: Join Group No Response, UserId:************, Group Id: f62bbfdff32000, Request Time:2024.03.17-07.00.18`

  so etwas zu finden ist …

**Lösungsansatz:**

- Ihr benötigt ein Tool mit dem Ihr dann den Redis Eures Clusters eine Query senden könnt. (z.B.: Demo von Navicat 16 for Redis)
- Als Zugang nutzt Ihr die selben Daten aus Eurem Cluster (schaut in ServerParamConfig_All.ini)
- Ihr Braucht die SceneID des SceneServer der die Meldung:

  `USGChatSubsystem:: Join Group No Response, U..`

  ausgibt
- Ihr braucht die Group Id des Fehlenden Chats … diese steht in der Meldung
- Jetzt müsst Ihr die passende Query vorbereiten. ggf. in einem txteditor

  ```
  DEL chat:g:u:#Group Id#
  SADD chat:g:u:#Group Id# #SceneID#
  DEL chat:g:g: #Group Id#
  SET chat:g:g: #Group Id# "{\"ID\":\"#Group Id#\",\"Name\":\"ncDCO7UHJzO7\",\"Pwd\":\"\",\"GroupType\":10,\"Avatra\":\"\",\"ManagerID\":   \"#SceneID#\",\"Notification\":\"\",\"Introduction\":\"\",\"Members\":null}"
  ```
- In meinem Fall:

  ```
  DEL chat:g:u:f76358558b2000
  SADD chat:g:u:f76358558b2000 500002
  DEL chat:g:g: f76358558b2000
  SET chat:g:g: f76358558b2000 "{\"ID\":\"f76358558b2000\",\"Name\":\"ncDCO7UHJzO7\",\"Pwd\":\"\",\"GroupType\":10,\"Avatra\":\"\",\"ManagerID\":\"500002\",\"Notification\":\"\",\"Introduction\":\"\",\"Members\":null}"
  ```
- Da bei Mir Nahe und Präfektur weg waren brauche ich den Block 2 mal pro SceneServer mit unterschiedlichen #Group Id#
- Ich weiß nicht ob der Name ncDCO7UHJzO7 relvant ist. 
  Bei mir habe ich ncDCO7UHJzO7 und ncDCO7UHJzO9 verwendet.
  Eines davon schein Panda und das andere Hund zu bedeuten.
  Sollten Nahe und Präfektur verschaucht sein. Versucht die Anweisung zu wiederholen und die Namen anderes herrum.