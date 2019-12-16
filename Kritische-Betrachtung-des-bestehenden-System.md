In dem folgenden Kapitel wollen wir von unserem System einen Schritt zurückgehen und dieses aus einem kritischen Blickwinkel betrachten. Hierbei sollen mögliche Alternativen in der Architektur und der verwendeten Technologien gefunden und mit dem aktuellen System verglichen werden.

> Begründungen wieso wir uns gegen jene Alterantiven entschieden haben, werden in diesem Stil verfasst.

# Erinnerung Ziel

Unser Ziel ist es eine Anwendung zu erstellen, die es dem Benutzer erleichtern soll, Informationen über das Gemälde, vor welchem er sich befindet, zu erhalten. Besonders wichtig ist uns dabei der Gedanke, dass der Benutzer nicht extra eine native App auf seinem Smartphone installieren muss, da das mit einem zu großen Aufwand verbunden ist.
Des Weiteren war ein wichtiger Punkt für uns, dass die Gemälde im Museum eine größere Gewichtung haben als das Handy des Benutzers, denn in einem Museum möchte man nicht mit seinem Smartphone beschäftigt sein, sondern man möchte sich auf die Bilder konzentrieren.
Unsere Anwendung soll so konzipiert sein, dass man die Informationen über bestimmte Gemälde über Kopfhörer anhören kann und das Smartphone dabei in der Hosentasche lassen kann. Natürlich kann man die Informationen aber auch visuell einsehen. 

https://github.com/dsterle/EPWS2019PawlowskiSterle/wiki/Worum-geht-es%3F/_edit

# Mögliche Alternativen

Mithilfe der Technik Brainstorming und eine betrachten diverser, ähnlicher Systeme haben sich folgende Alternativen über die Erstellung eines digitalen Museumsführers ergeben:

## Speziell entwickelte Hardware

In vielen Museen werden speziell entwickelte Hardware-Geräte inklusive Kopfhörer ausgeteilt, auf denen man eine Nummer o.Ä. eintippen muss, die man ebenfalls auf den Ausstellungsstücken findet. Anschließend wird eine Audiodatei über das gewünschte Kunstwerk abgespielt.

> Diese Alternative stimmt nicht mit unserer Idee überein, da die Anwendnung nicht auf dem Smartphone des Nutzers bedient wird, sondern auf einem speziell für diesen Anwendnungsfall entwickelten Gerät. Wir haben uns gegen diese ALternative entschieden, da die User Experience des Nutzers auf seinem eigenen Device deutlich positiver ist.

## Native App mit Bluetooth Beacons

Eine weitere Alternative wäre die Umsetzung einer App und eine Standortermittlung mithilfe von Bluetooth Beacons. Sobald der Nutzer in die Nähe eines Ausstellungsstücks geht, werden dem Nutzer die Informationen über dieses bereitgestellt.

> Die Umsetzung mithilfe von Bluetooth Beacons war eine der ersten Ideen, die wir in den Anfängen des Projekts hatten. Wir haben uns letztendlich doch dagegen entschieden, da die INstallationen einer nativen App auf dem Smartphone mit sehr großem Aufwand verbunden ist und diese lediglich bei dem Besuch in dem Museum benutzt werden kann.

## Web App mit Bluetooth

Diese Idee unterscheidet sich von der vorigen lediglich darin, keine native App zu entwickeln, sondern eine Web App. Die Standortermittlung soll ebenfalls mithilfe von Bluetooth Beacons funktionieren.

> Das Problem ist, dass die einzige API (Web-Bluetooth), die das Scannen von Bluetooth Beacons im Web ermöglichen soll, noch nicht vollständig in den Browsern implementiert ist. Man kann sich bis jetzt nur aus dem Browser heraus mit anderen Bluetooth Geräten verbinden, jedoch nicht nach Beacons scannen. Die Funktionalität ist allerdings schon in der webbluetooth API dokumentiert. https://webbluetoothcg.github.io/web-bluetooth/scanning.html

## QR-Code Scanner

Diese Alternative beschreibt die Idee in die Nähe jedes Ausstellungsstücks einen QR-Code zu positionieren, der anschließend vom Nutzer gescannt werden kann. Im Browser wird nun ein Link geöffnet, mit welcher das Smartphone des Nutzers auf eine Website gelangt, auf der Informationen über das Kunstwerk angezeigt werden.

> Bei dieser Idee treffen wir auf das grpße Problem, dass die User Journey sehr umständlich ist. Nach jedem angeschauten Gemälde muss der Nutzer seinen Browser schließen seinen QR-Code Scanner erneut öffnen und auf den gewünschten, neuen QR-Code richten. Des Weiteren verfügt nicht jedes Smartphone über einen QR-Code Scanner und so wäre das System für Nutzer mit einem solchen Smartphone gänzlich unbrauchbar.

## Das aktuelle Sytem mit kleineren Änderungen

### NFC-Tag und NFC-Reader tauschen

Eine denkbare Möglichkeit wäre es, dem Nutzer statt eines NFC-Tags einen Microcontroller inklusive NFC-Scanner auszuleihen und an den Ausstellungsstücken einen NFC-Tag anzubringen.

> Der Vorteil hierbei wäre, dass der Nutzer ebenfalls mit seinem Smartphone den NFC-Tag an den Ausstellungsstücken scannen können. Der Nachteil jedoch ist, dass der Microcontroller, den der Nutzer ausgeliehen bekommt wesentlich größer und undhandlicher sein wird als ein NFC-Tag von der Größe eines Chips oder einer Karte. Des Weiteren müssen die Microcontroller mit einer Batterie versehen und augeladen werden und so kann es passieren, dass während der Benutzung ein Controller leer wird, was sich sehr negativ auf die User Experience auswirkt. Außerdem möchten wir in unserem System dem Nutzer den Gegenstand in die Hand geben, bei dem am wenigsten kaputt gehen kann.