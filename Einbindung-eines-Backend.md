# Wieso braucht dieses Projekt ein Backend?

Da dieses System in der Lage sein soll Informationen über gewünschte Gemälde bereitzustellen, muss es irgendeine Instanz im Hintergrund geben, die diese Informationen zur Verfügung stellt, wie beispielsweise eine Datenbank. Bisher hatten wir es aus Testgründen so gelöst, dass alle diese Informationen inklusive der Audiodateien auf dem Frontend Server lagen und beim aufrufen mitgeladen werden, was jedoch aus Sicht der Performance nicht haltbar ist.
Alleine dieser Grund spricht eindeutig dafür, dass dieses System über eine reine Frontend Anwendung hinausgeht und ein Backend entwickelt werden muss. Welche Anforderungen an dieses gestellt werden, wird im nächsten Kapitel dargestellt.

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

Dieser erste Ansatz der Modellierung veranschaulicht die Möglichkeiten von Datenspeicherung, die für diese Anwendung in Frage kommen.

Zuerst einmal hat die Frontend Anwendung einen lokalen Speicher, welcher zwar keine Backend Instanz darstellt, aber ebenfalls für Datenspeicherung benutzt werden kann. Das Problem hierbei ist jedoch (wie oben bereits beschrieben), wenn alle Daten auf der Frontend Seite liegen (Texte und Audiodateien jedes Gemäldes), wird dies zu einem sehr großen Performance Problem. Des Weiteren braucht jeder Nutzer für die MQTT-Verbindung einen eindeutigen Client-Namen, der in einer Frontend Anwendung nicht zugeteilt werden kann, da ein einzelnes Smartphone keine Referenzen auf die bereits verbunden Smartphones hat.

Für dieses System ist also eine serverseitige Komponente notwendig, die in diesem Modellierungsansatz von einer API und einer Datenbank charakterisiert wird. Die API ist dazu da, der Frontend Anwendung auf Anfrage gewünschte Daten aus der Datenbank zur Verfügung zu stellen oder diese zu verändern. Eine serverseitige API alleine würde nicht in Frage kommen, da so bei gleichzeitigen Anfragen mehrere Nutzer Race Conditions entstehen würden.