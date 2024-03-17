Wenn der Präfektur und/oder Nahe Chat weg ist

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
- Jetzt müsst Ihr die passende Query vorbereiten. Ggf in einem txteditor