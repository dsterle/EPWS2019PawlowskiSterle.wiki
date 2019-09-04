### QR-Code

Der Nutzer soll Informationen über ein Gemälde auf seinem Smartphone angezeigt bekommen. Unsere Idee ist ein QR-Code neben den Gemälden, der eine URL spezifiziert. Sobald man diesen scannt wird auf dem Smartphone die URL geöffnet.

> Wir haben uns gegen diese Idee entschieden, da zum einen nicht jeder Nutzer einen QR-Code Scanner installiert hat und zum anderen die User Journey sehr kompliziert ist: QR-Code Scanner suchen vor ein Gemälde halten, eventuell ist das Licht schlecht oder andere Leute versperren den Weg usw...

### Idee Bluetooth Beacons

Man kann mithilfe des Webbrowsers nach BLE Beacons scannen, ohne eine App instaliert haben zu müssen. Der Benutezr soll also nur eine Website öffnen und somit nach in der Nähe liegenden Beacons scannen können.

> Das Problem ist, dass die API mit der wir arbeiten (webbluetooth) noch nicht vollständig in den Browsern implementiert ist. Man kann sich bis jetzt nur aus dem Browser heraus mit anderen Bluetooth Geräten verbinden, jedoch nicht nach Beacons scannen. Die Funktionalität ist allerdings schon in der webbluetooth API dokumentiert, wird allerdings noch in den Browsern implementiert. https://webbluetoothcg.github.io/web-bluetooth/scanning.html

### Javascript Framework VueJS

Das Problem ist, dass wir für eine Reihe aus Gemälden einen ähnlichen Screen erzeugen wollen. Das Bild soll immer an der selben Stelle stehen, der Titel soll immer gleich zentriert sein usw... Also brauchen wir eine Technologie, mit der man Screenelemente generalisieren kann und auf unterschiedlichen Content übertragen kann, ohne jedes mal das Design und die Funktionen neu zu erstelen.

> Wir haben uns für VueJS entschieden, da wir bereits in der Vorlesung einen Workshop dazu gemacht hatten und uns ein wenig genauer in dieses Framework hineinlesen wollen. Des Weiteren hat uns die Dokumentation von VueJS sehr zugesagt. Zur Auswahl stand noch ReactJS, welches für unsere Zwecke jedoch etwas zu umfangreich ist.

### Idee NFC

Unsere Idee ist, dass der Nutzer bei einem Museumsbesuch sein Handy in der Hosentasche lassen kann und mit diesem nur über Kopfhörer verbunden ist. Sobald der Nutzer nun ein externes Gerät oder einen Chip vor ein Gemälde hält, so öffnet sich im Internetbrowser eine Seite und eine Audiodatei beginnt zu spielen. Der Nutzer soll hierbei keine Anwendung extra installieren müssen, sondern lediglich die Website des Cranach Archivs aufrufen müssen.

> Unsere Idee ist dieses Konzept mit NFC umzusetzen, bei der der Nutzer einen NFC-Tag vom Museum erhält und mit diesen vor ein Gemälde halten kann, an welchen Microcontroller mit NFC-Lesegeräten installiert sind.