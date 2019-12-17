In dem folgenden Kapitel wollen wir von unserem System einen Schritt zurückgehen und dieses aus einem kritischen Blickwinkel betrachten. Hierbei sollen mögliche Alternativen in der Architektur und der verwendeten Technologien gefunden und mit dem aktuellen System verglichen werden.

> Begründungen wieso wir uns gegen jene Alterantiven entschieden haben, werden in diesem Stil verfasst.

# Erinnerung Ziel

Unser Ziel ist es eine Anwendung zu erstellen, die es dem Benutzer erleichtern soll, Informationen über das Gemälde, vor welchem er sich befindet, zu erhalten. Besonders wichtig ist uns dabei der Gedanke, dass der Benutzer nicht extra eine native App auf seinem Smartphone installieren muss, da das mit einem zu großen Aufwand verbunden ist.
Des Weiteren war ein wichtiger Punkt für uns, dass die Gemälde im Museum eine größere Gewichtung haben als das Handy des Benutzers, denn in einem Museum möchte man nicht mit seinem Smartphone beschäftigt sein, sondern man möchte sich auf die Bilder konzentrieren.
Unsere Anwendung soll so konzipiert sein, dass man die Informationen über bestimmte Gemälde über Kopfhörer anhören kann und das Smartphone dabei in der Hosentasche lassen kann. Natürlich kann man die Informationen aber auch visuell einsehen. 

https://github.com/dsterle/EPWS2019PawlowskiSterle/wiki/Worum-geht-es%3F/_edit

# Mögliche Alternativen

Mithilfe der Technik Brainstorming und dem Betrachten diverser, ähnlicher Systeme haben sich folgende Alternativen über die Erstellung eines digitalen Museumsführers ergeben:

## Speziell entwickelte Hardware

In vielen Museen werden speziell entwickelte Hardware-Geräte inklusive Kopfhörer ausgeteilt, auf denen man eine Nummer o.Ä. eintippen muss, die man ebenfalls auf den Ausstellungsstücken findet. Anschließend wird eine Audiodatei über das gewünschte Kunstwerk abgespielt.

> Diese Alternative stimmt nicht mit unserer Idee überein, da die Anwendung nicht auf dem Smartphone des Nutzers bedient wird, sondern auf einem speziell für diesen Anwendungsfall entwickelten Gerät. Wir haben uns gegen diese Alternative entschieden, da die User Experience des Nutzers auf seinem eigenen Device deutlich positiver ist. Unser Ziel ist es dem Nutzer möglichst wenige Dinge geben zu müssen, so dass dieser die Möglichkeit hat sein eigenes Device, oder auch seine eigenen Kopfhörer zu verwenden.

## Native App mit Bluetooth Beacons

Eine weitere Alternative wäre die Umsetzung einer App und eine Standortermittlung mithilfe von Bluetooth Beacons. Sobald der Nutzer in die Nähe eines Ausstellungsstücks geht, werden dem Nutzer die Informationen über dieses bereitgestellt.

> Die Umsetzung mithilfe von Bluetooth Beacons war eine der ersten Ideen, die wir in den Anfängen des Projekts hatten. Wir haben uns letztendlich doch dagegen entschieden, da die Installation einer nativen App auf dem Smartphone mit sehr großem Aufwand verbunden ist und diese lediglich bei dem Besuch in dem Museum benutzt werden kann. Weiterhin kann die Raumgestaltung, insbesondere, wenn die Gemälde zu nah aneinander platziert sind, können diverse Komplikationen sowohl bei der Installation des Systems in das Museum, als auch bei der Nutzung des Systems auftauchen.

## Web App mit Bluetooth

Diese Idee unterscheidet sich von der vorigen lediglich darin, keine native App zu entwickeln, sondern eine Web App. Die Standortermittlung soll ebenfalls mithilfe von Bluetooth Beacons funktionieren.

> Das Problem ist, dass die einzige API (Web-Bluetooth), die das Scannen von Bluetooth Beacons im Web ermöglichen soll, noch nicht vollständig in den Browsern implementiert ist. Man kann sich bis jetzt nur aus dem Browser heraus mit anderen Bluetooth Geräten verbinden, jedoch nicht nach Beacons scannen. Die Funktionalität ist allerdings schon in der webbluetooth API dokumentiert. https://webbluetoothcg.github.io/web-bluetooth/scanning.html

## QR-Code Scanner

Diese Alternative beschreibt die Idee in die Nähe jedes Ausstellungsstücks einen QR-Code zu positionieren, der anschließend vom Nutzer gescannt werden kann. Im Browser wird nun ein Link geöffnet, mit welcher das Smartphone des Nutzers auf eine Website gelangt, auf der Informationen über das Kunstwerk angezeigt werden.

> Bei dieser Idee treffen wir auf das große Problem, dass die User Journey sehr umständlich ist. Nach jedem angeschauten Gemälde muss der Nutzer seinen Browser schließen seinen QR-Code Scanner erneut öffnen und auf den gewünschten, neuen QR-Code richten. Des Weiteren verfügt nicht jedes Smartphone über einen QR-Code Scanner, oder der Nutzer weiß gar nicht, dass ein QR-Code Reader auf dessen Smartphone bereits installiert ist, was zu weiteren Kommunikationsproblemen führen kann.

## Das aktuelle Sytem mit kleineren Änderungen

### NFC-Tag und NFC-Reader tauschen

Eine denkbare Möglichkeit wäre es, dem Nutzer statt eines NFC-Tags einen Microcontroller inklusive NFC-Scanner auszuleihen und an den Ausstellungsstücken einen NFC-Tag anzubringen.

> Der Vorteil hierbei wäre, dass der Nutzer ebenfalls mit seinem Smartphone den NFC-Tag an den Ausstellungsstücken scannen können. Der Nachteil jedoch ist, dass der Microcontroller, den der Nutzer ausgeliehen bekommt wesentlich größer und undhandlicher sein wird als ein NFC-Tag von der Größe eines Chips oder einer Karte. Des Weiteren müssen die Microcontroller mit einer Batterie versehen und augeladen werden und so kann es passieren, dass während der Benutzung ein Controller leer wird, was sich sehr negativ auf die User Experience auswirkt. Außerdem möchten wir in unserem System dem Nutzer den Gegenstand in die Hand geben, bei dem am wenigsten kaputt gehen kann.

### Alle Informationen über Gemälde per MQTT schicken

Alternativ zu dem bisherigen System, könnte man ebenfalls einfach alle Informationen über das gewünschte Gemälde per MQTT zu schicken, statt nur der ID des Gemäldes, wie es aktuell der Fall ist.

> Auf den ersten Blick mag diese Lösung naheliegender sein, als die ID des Gemäldes über MQTT zu schicken und dann noch eine Request an eine Datenbank aus dem Frontend des Nutzers heraus zu machen. Das Problem ist jedoch, dass die Daten so auf den einzelnen Microcontrollern gespeichert werden müssten. Möchte man diese Daten also verändern, so muss man auf ALLE Microcontroller ein neues Programm kompilieren, was bei hunderten von Ausstellungsstücken mit einem sehr hohen Aufwand verbunden ist. Aus diesem Grund haben wir uns dazu entschieden, die Übergabe der ID per MQTT und das Anfragen nach den jeweiligen Informationen des Gemäldes voneinander zu entkoppeln, um eine möglichst hohe Flexibilität zu gewährleisten.