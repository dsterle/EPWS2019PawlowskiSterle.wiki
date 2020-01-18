# Datenspeicherung

## Welche Daten müssen nicht in der Datenbank gespeichert werden?

Die Informationen der Künstler und der Gemälde sind für jeden Benutzer gleich und müssen performant geändert werden können, weshalb diese Daten in einer Datenbank auf dem Webserver gespeichert werden sollten. Dann gibt es noch Informationen über das individuelle Verhalten der Nutzer, wie die Einstellungen, der Bilderverlauf oder das zuletzt angesehene Gemälde. Solche Informationen müssen ebenfalls gespeichert werden, damit der Nutzer Zugriff auf diese Informationen hat, selbst nachdem die Website verlassen wurde. Nun stellt sich die Frage, welche Möglichkeiten der Speicherung dieser Daten existieren und welche für unseren Use Case am besten geeignet ist.

## HTTP-Cookies

HTTP-Cookies sind Textinformationen, welche vom Webserver oder einem Skript erzeugt und vom Browser des Nutzers gespeichert werden können. Bei erneuten Besuchen der Website, kann der Browser auf diese zugreifen, um bestimmte Informationen, die beim letzten Besuch der Website gespeichert worden sind, wieder aufzurufen. Dadurch kann das individuelle Nutzerverhalten gespeichert und verwendet werden. Jedoch bergen Cookies Sicherheitsrisiken, wie z.B. Web-Tracking. Aber auch aus Sicht des Datenschutzes haben Cookies manche Nachteile, da der Nutzer beispielsweise über die Speicherung der Informationen informiert werden, und dieser diese akzeptieren muss, damit diese Informationen gespeichert werden können.

## Browser-Cache

Der Browser-Cache ist ein Puffer-Speicher, der so ähnlich funktioniert, wie ein HTTP-Cookie, denn die Daten werden ebenfalls vom Browser lokal gespeichert. Allerdings können beim Cache nicht nur Textinformationen gespeichert werden, sondern auch beispielsweise Bilder. Hauptzweck des Caches ist es, Informationen, die der Browser beim ersten Abrufen einer Website geladen hat, zwischenzuspeichern und beim nächsten Besuch nach Möglichkeit aus dem Cache lädt, anstatt diese von der Website zu laden, was wesentlich performanter und ressourcensparender ist. Dies bietet also auch die Möglichkeit Einstellungen zu speichern. Weiterhin gibt es beim Cache weniger Sicherheitsrisiken und Probleme bezüglich des Datenschutzes als beim Cookie, da der Zugriff auf den Cache geschützter ist als bei Cookies.

## Benutzerprofil

Weiterhin gibt es die Möglichkeit, dass der Nutzer ein Benutzerprofil anlegt, indem die Informationen abgespeichert werden. Dieses müsste allerdings in der Datenbank des Webservers gespeichert werden. Im Vergleich zur lokalen Speicherung der Daten ist diese Art der Datenspeicherung sicherer vor Verlust der Daten und vor allem durch Angriffe von Cyberkriminellen.


## Welche Art der Datenspeicherung ist nun am effizientesten?

Ein Benutzerprofil ist mit viel Aufwand für den User verbunden (Anmeldedaten eingeben, Email-Verifizierung etc.), was nicht unser Ziel ist. Unser Ziel für den User ist eine einfache und schnelle Bedienung der App, die vor Allem unkompliziert ist.<br>
Cookies können ähnlich effizient Daten speichern wir der Browser-Cache, jedoch bergen Cookies viele Nachteile im Vergleich zum Cache. Denn Cookies können lediglich Textinformationen speichern, was zukünftige Implementierungen erschweren könnte. Weiterhin muss der Nutzer Cookies akzeptieren, damit diese genutzt werden können, was manche Nutzer eventuell nicht möchten. Außerdem ist der Cache sicherer als Cookies von Angriffen durch Dritte.<br>
Daher haben wir uns für die lokale Datenspeicherung durch den Browser-Cache entschieden.