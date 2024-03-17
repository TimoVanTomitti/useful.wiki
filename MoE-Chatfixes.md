- [de](#de)
- [en](#en)

###### de
## Wenn der Präfektur und/oder Nahe Chat weg ist

**Fehlerbild:**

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



###### en
## If the Prefecture and/or Nearby Chat is Missing

**Error Description:**

- In the chat window before input, you should normally be able to switch to Prefecture or Nearby... if that doesn't work.
- In the chat window before input, it says "Connect."
- If you find something like this in the log or in the live output of the SceneServers:

  `USGChatSubsystem:: Join Group No Response, UserId:************, Group Id: f62bbfdff32000, Request Time:2024.03.17-07.00.18`

**Solution Approach:**

- You need a tool to send a query to the Redis of your cluster. (e.g., Demo of Navicat 16 for Redis)
- Use the same data from your cluster as access. (check ServerParamConfig_All.ini)
- You need the SceneID of the SceneServer that outputs the message:

  `USGChatSubsystem:: Join Group No Response, U..`

- You need the Group Id of the missing chat... this is in the message.
- Now you need to prepare the appropriate query, possibly in a text editor.

  ```
  DEL chat:g:u:#Group Id#
  SADD chat:g:u:#Group Id# #SceneID#
  DEL chat:g:g: #Group Id#
  SET chat:g:g: #Group Id# "{\"ID\":\"#Group Id#\",\"Name\":\"ncDCO7UHJzO7\",\"Pwd\":\"\",\"GroupType\":10,\"Avatra\":\"\",\"ManagerID\":   \"#SceneID#\",\"Notification\":\"\",\"Introduction\":\"\",\"Members\":null}"
  ```
- In my case:

  ```
  DEL chat:g:u:f76358558b2000
  SADD chat:g:u:f76358558b2000 500002
  DEL chat:g:g: f76358558b2000
  SET chat:g:g: f76358558b2000 "{\"ID\":\"f76358558b2000\",\"Name\":\"ncDCO7UHJzO7\",\"Pwd\":\"\",\"GroupType\":10,\"Avatra\":\"\",\"ManagerID\":\"500002\",\"Notification\":\"\",\"Introduction\":\"\",\"Members\":null}"
  ```
- Since Prefecture and Nearby were missing for me, I need to use the block twice per SceneServer with different #Group Id#s.
- I'm not sure if the name ncDCO7UHJzO7 is relevant. In my case, I used ncDCO7UHJzO7 and ncDCO7UHJzO9. One of them seems to mean Panda and the other Dog. If Prefecture and Nearby are missing, try repeating the instruction and reversing the names.