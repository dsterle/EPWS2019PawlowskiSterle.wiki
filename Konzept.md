![Bild von unserem Konzept](https://github.com/dsterle/cranach_erweiterte_interaktion/blob/master/_material/konzept.png)



### User Journey

Als allererstes bekommt der Benutzer das Passwort für das WLAN-Netzwerk des Museums und kann sich mit diesem verbinden.
Als nächstes wird dem Benutzer ein NFC-Tag ausgehändigt. Auf diesem NFC-Tag befindet sich eine Nummer. Anschließend öffnet er auf seinem Smartphone die Website des Museums und kann diese Nummer im Frontend eingeben.
Bei seinem Museumsbesuch kann der Nutzer nun zu einem beliebigen Gemälde gehen. Vor jedem Gemälde ist ein Microcontroller mit einem NFC-Lesegerät angebracht. Damit sich die URL mit spezifischen Informationen zu einem Gemälde öffnet, muss der Nutzer lediglich zu eben diesem gehen und kann seinen NFC-Tag vor den Microcontroller halten.

### Behind the scenes

Jeder NFC-Tag ist mit einer <<user_ID>> ausgestattet und jedes Gemälde mit einer <<painting_ID>>.
Die Nummer die der Nutzer am Anfang in das Frontend der Museums-Website eingibt ist die <<user_ID>>.
Sobald ein Nutzer seinen NFC-Tag vor einen Microcontroller hält, liest das jeweilige NFC-Lesegerät die <<user_ID>> aus
und published eine Nachricht mit dem topic <<user_ID>> und dem Inhalt <<painting_ID>>. Die Website, die auf dem Smartphone des Nutzers offen ist subscribed das topic <<user_ID>>
Nun weiß die Website welche URL sie öffnen muss: 

> /user/<<user_ID>>/painting/<<Painting_ID>>

