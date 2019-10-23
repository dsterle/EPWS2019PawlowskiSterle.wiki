Das folgende Logbuch beinhaltet Entscheidungen, die im Rahmen des Moduls "Webdevelopment" entstanden sind.

---

### QR-Code

Der Nutzer soll Informationen über ein Gemälde auf seinem Smartphone angezeigt bekommen. Unsere Idee ist ein QR-Code neben den Gemälden, der eine URL spezifiziert. Sobald man diesen scannt wird auf dem Smartphone die URL geöffnet.

> Wir haben uns gegen diese Idee entschieden, da zum einen nicht jeder Nutzer einen QR-Code Scanner installiert hat und zum anderen die User Journey sehr kompliziert ist: QR-Code Scanner suchen vor ein Gemälde halten, eventuell ist das Licht schlecht oder andere Leute versperren den Weg usw...

### Idee Bluetooth Beacons

Man kann mithilfe des Webbrowsers nach BLE Beacons scannen, ohne eine App instaliert haben zu müssen. Der Benutezr soll also nur eine Website öffnen und somit nach in der Nähe liegenden Beacons scannen können.

> Das Problem ist, dass die API mit der wir arbeiten (webbluetooth) noch nicht vollständig in den Browsern implementiert ist. Man kann sich bis jetzt nur aus dem Browser heraus mit anderen Bluetooth Geräten verbinden, jedoch nicht nach Beacons scannen. Die Funktionalität ist allerdings schon in der webbluetooth API dokumentiert, wird allerdings noch in den Browsern implementiert. https://webbluetoothcg.github.io/web-bluetooth/scanning.html

### Javascript Framework VueJS

Das Problem ist, dass wir für eine Reihe aus Gemälden einen ähnlichen Screen erzeugen wollen. Das Bild soll immer an der selben Stelle stehen, der Titel soll immer gleich zentriert sein usw... Also brauchen wir eine Technologie, mit der man Screenelemente generalisieren kann und auf unterschiedlichen Content übertragen kann, ohne jedes mal das Design und die Funktionen neu zu erstelen.

> Wir haben uns für VueJS entschieden, da wir bereits in der Vorlesung einen Workshop dazu gemacht hatten und uns ein wenig genauer in dieses Framework hineinlesen wollen. Des Weiteren hat uns die Dokumentation von VueJS sehr zugesagt. Zur Auswahl stand noch ReactJS, welches für unsere Zwecke jedoch etwas zu umfangreich ist.

### Designentscheidungen

> Wir haben uns für einen Mobile First Ansatz entschieden, da der Nutzer im Museum im wahrscheinlichsten Fall die Anwendung mit dem Smartphone bedient. Unsere Anwendung ist darauf ausgelegt, dass der Nutzer im Idealfall sein Smartphone in der Hosentasche lassen kann und sich die spezifischen Informationen zu einem Gemälde über Kopfhörer anhören kann, indem er lediglich den NFC-Tag vor einen Microcontroller hält. Der zweite Anwendungsfall wäre, dass der Nutzer sich lieber die Informationen durchlesen möchte. Für diesen Fall werden auf der Website nicht nur Audiodateien abgespielt, sondern die Informationen werden auch visuell dargestellt. Unsere Anwendung ist derzeit noch nicht responsive, wäre aber, sollten wir das Projekt über längeren Zeitraum verfolgen, eine Überlegung wert (eventuell hat der Nutzer ein iPad, oder eine Smartwatch, ...). Mockups und unseren Styleguide finden Sie hier: https://www.figma.com/file/FNNS1oMtWXAHqQP4qxJbVq/Cranach-erweiterte-Interaktion?node-id=0%3A1

### Idee NFC

Unsere Idee ist, dass der Nutzer bei einem Museumsbesuch sein Handy in der Hosentasche lassen kann und mit diesem nur über Kopfhörer verbunden ist. Sobald der Nutzer nun ein externes Gerät oder einen Chip vor ein Gemälde hält, so öffnet sich im Internetbrowser eine Seite und eine Audiodatei beginnt zu spielen. Der Nutzer soll hierbei keine Anwendung extra installieren müssen, sondern lediglich die Website des Cranach Archivs aufrufen müssen.

> Unsere Idee ist dieses Konzept mit NFC umzusetzen, bei der der Nutzer einen NFC-Tag vom Museum erhält und mit diesen vor ein Gemälde halten kann, an welchen Microcontroller mit NFC-Lesegeräten installiert sind.

### MQTT als Protokoll zur Umsetzung des Publish-Subscribe Paradigmas

Message Queuing Telemetry Transport (MQTT) ist ein leichtgewichtiges offenes Nachrichtenprotokoll, welches Machine-to-Machine-Kommunikation ermöglicht. Es wurde entwickelt, um Nachrichten effizient zu transportieren und dabei ressourcensparend zu sein, weshalb es sich sehr gut für den IOT-Bereich eignet.

> Wir haben uns für dieses Protokoll entschieden, da es für uns das geeignetste Protokoll zu sein scheint, um unseren Use Case zu erfüllen. In unserem System werden lediglich minimale Informationen ausgetauscht und das auch nur, wenn eine Veränderung eintritt (User hält NFC Tag an das Gemälde). Daher eignet sich zunächst einmal das Publish-Subscribe Paradigma für die Datenübertragung sehr gut. MQTT wurde extra für dieses Paradigma entwickelt und ermöglicht durch seine TLS-Erweiterung eine sichere Übertragung. Durch die lose Kopplung zwischen den Kommunikationspartnern kann eine schnelle Datenübertragung ermöglicht werden, auch zwischen mehreren Kommunikationspartnern.

### howler.js als Javascript Framework für Audiomanipulation

> Wir haben uns innerhalb des Kurses "Frontend-Development 1" mit einem Javascript Framework names howler.js beschäftigt, mit welchem man Audiodateien abspielen und manipulieren kann. Wir benutzen dies ebenfalls in unserem Projekt um die Audios über die Gemäldeinformationen abspielen zu können.