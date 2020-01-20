## Definition

> Die Marktreife eines Produktes ist erreicht, wenn das angebotene Produkt den Anforderungen des Marktes entspricht und bei Käufern auf Akzeptanz trifft.

## Der Kunde

In dem Falle dieser Anwendung ist der Kunde ein Museumsleiter, welcher das System in die Infrastruktur seines Museums installieren möchte. Seine Anforderungen sind ein nutzbares, getestetes System geliefert zu bekommen, welches über ein gewissen Zeitraum, in Form einer Dienstleistung, innerhalb des Museums installiert werden kann. Die Dauer der Installation hängt hierbei stark von der Größe und den Öffnungszeiten des Museums ab. Während der Installationszeit, soll das Museum weiterhin, ohne maßgebliche Einschränkungen, besuchbar sein.

## Wie soll das System am Ende aussehen?

Da die Anwendung inGuide auf die Kommunikation mit diversen NFC-Geräten angewiesen ist, wird das Gesamtbild des Systems keine einzelne Software sein, sondern ein Netzwerk aus diversen Hardware- und Softwarekomponenten, welche hier aufgelistet werden:

Hardware
* NFC-Chips
* NFC-Lesegeräte
* Microcontroller
* Falls nötig: Diverse Geräte zur WLAN-Anbindung (Router, Access Point, LAN-Netzwerkkabel, ...)

Software
* Frontend Anwendung: Hier läuft die Anwendung, die der Museumsbesucher auf seinem Smartphone öffnet
* Backend Serveranwendung: Hier werden die Chips und die jeweiligen Museumsbesucher verwaltet und Daten aus der Datenbank ausgelesen und gespeichert
* Datenbankmanagementsystem
* Software für Microcontroller: Hier werden die NFC-Chips ausgelesen, um so die Museumsbesucher zu identifizieren und den jeweiligen Gemälden zuzuordnen

## Zielsetzung

Bezogen auf unsere Zielsetzung, sollen die einzelnen Softwarekomponenten so weit wie möglich entwickelt und evaluiert werden. Hierbei sollen Testkomponenten, wie beispielsweise der Datensatz der einzelnen Gemälde, welcher vorher aus Testzwecken nur ein einzelnes JSON-File war, nun in einen realen Anwendungskontext gebracht werden und in eine Datenbank eingetragen werden. Ein weiterer Fokus soll darauf gelegt werden das System zu evaluieren und die Frontend Anwendung dementsprechend in UI/UX-Design so weit wie möglich zu umzusetzen.