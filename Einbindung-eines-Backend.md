# Wieso braucht dieses Projekt ein Backend?

Da dieses System in der Lage sein soll Informationen über gewünschte Gemälde bereitzustellen, muss es irgendeine Instanz im Hintergrund geben, die diese Informationen zur Verfügung stellt, wie beispielsweise eine Datenbank. Bisher hatten wir es aus Testgründen so gelöst, dass alle diese Informationen inklusive der Audiodateien auf dem Frontend Server lagen und beim aufrufen mitgeladen werden, was jedoch aus Sicht der Performance nicht haltbar ist.

Des Weiteren muss das System im Hintergrund verwalten, welche NFC-Chips ausgeliehen wurden und welche noch zur Verfügung stehen.

Alleine diese zwei Gründe sprechen eindeutig dafür, dass dieses System über eine reine Frontend Anwendung hinausgeht und ein Backend entwickelt werden muss. Welche Anforderungen an dieses gestellt werden, wird im nächsten Kapitel dargestellt.

# Anforderungen

| ID | Anforderungen |
|:---|:---|
| 1 | Das System muss fähig sein Texte und Audiodateien über Gemälde persistent zu speichern und dem Benutzer auf Wunsch zur Verfügung zu stellen. |
| 2 | Das System muss fähig sein die Information, ob ein NFC-Chip ausgeliehen ist oder nicht, zu verwalten. |
| 3 | Das System muss fähig sein einem Nutzer anhand seinen NFC-Chips eine eindeutige Kennung für die MQTT-Verbindung bereitzustellen |
| 4 | Das System muss dem Rezeptionisten die Möglichkeit bieten, bei der Rückgabe eines NFC-Chips den Status, ob dieser ausgeliehen wurde, zu verändern. |
| 5 | Das System muss fähig sein die Gemälde, die sich ein Nutzer angeschaut hat zu speichern und diesem auf Wunsch bereitzustellen |

# Erster Modellierungsansatz

![Erster Modellierungsansatz](https://github.com/dsterle/EPWS2019PawlowskiSterle/blob/master/_material/Backend%20erster%20Modellierungsansatz.png)