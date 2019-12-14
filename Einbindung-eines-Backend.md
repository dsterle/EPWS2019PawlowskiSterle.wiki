# Wieso braucht dieses Projekt ein Backend?

Da dieses System in der Lage sein soll Informationen über gewünschte Gemälde bereitzustellen, muss es irgendeine Instanz im Hintergrund geben, die diese Informationen zur Verfügung stellt, wie beispielsweise eine Datenbank. Bisher hatten wir es aus Testgründen so gelöst, dass alle diese Informationen inklusive der Audiodateien auf dem Frontend Server lagen und beim aufrufen mitgeladen werden, was jedoch aus Sicht der Performance nicht haltbar ist.
Alleine dieser Grund spricht eindeutig dafür, dass dieses System über eine reine Frontend Anwendung hinausgeht und ein Backend entwickelt werden muss. Welche Anforderungen an dieses gestellt werden, wird im nächsten Kapitel dargestellt.

# Anforderungen

Die hier aufgelisteten Anforderungen berücksichtigen noch nicht die Benutzer Evaluation.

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

# Welche Technologien kommen in Frage?

## API

Nach einer Recherche über die möglichen Technologien für die API, haben wir uns dazu entschieden diese in NodeJS zu entwickeln. Alternativ wäre Python ebenfalls eine Möglichkeit gewesen, welche jedoch mit mehr Aufwand verbunden wäre, da wir mit NodeJS bereits APIs entwickelt haben und die Vorteile von Python im Verhältnis zu dem Lernprozess nicht groß genug sind.

Der nächste Schritt wäre die Entscheidung einer Technologie bzw. eines Architekturstils für den NodeJS Server. Nach unserer Recherche haben sich aus dieser Frage heraus GraphQL und REST herauskristallisiert.

### REST 

Wir haben bereits REST APIs entwickelt und somit sind wir in der Lage zu sagen, dass die Anforderungen an das Backend mit  REST erfüllt werden können. Des Weiteren wäre der Erkenntnis- und Entwicklungsprozess wesentlich kürzer, als bei einer API mit GraphQL, da wir mit dieser Technologie bis dato noch nicht gearbeitet haben.

### GraphQL

Nach einem Tag Einlesen in GrapQL und dem Erstellen kleinerer Testanwendnungen haben sich hier einige Vorteile herauskristallisiert. Zum einen basiert GraphQL auf queries, sodass lediglich die Daten übertragen werden, die von dem Client angefragt wurden und somit Overfetching verhindert wird. Dies führt zu einer höheren Performance, da in den meisten Fällen weniger Daten übertragen werden müssen, was einen Vorteil für Smartphone Anwendungen darstellt. Im Vergleich hierzu müsste man bei REST für jede neue Kombination aus individuellen Datenabfragen einen neuen Endpunkt erstellen, den man mit einer URL abfragen kann.
Des Weiteren kann man bei GraphQL in ein Request des Clients mehrere queries schreiben, sodass nicht für jeden gewünschten Datensatz eine neue Anfrage übertragen wird.

### Schlussfolgerung

Nach Betrachten der Vor- und Nachteile von REST und GraphQL haben wir uns dazu entschieden für unsere API die Daten Abfrage- und Manipulationssprache GraphQL zu verwenden.

## Datenbank

Als Datenbak verwenden wir die NoSQL-Datenbank MongoDB. Da wir bisher noch keine Erfahrungen mit der Verwendnung von Datenbanken im Web-Kontext haben und auf der GraphQL-Website Dokumentationen über das Verbinden einer GraphQL-API mit einer MongoDB Datenbank sind, haben wir uns für eben diese entschieden.