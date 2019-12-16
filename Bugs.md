Bei der Evaluation sind wir auf diverse Bugs, vor allem bei IOS-Geräten, aufmerksam geworden:<br>

<ul>
<li> <b>IOS-Bugs:</b> </li>
<ul>
<li>"Ok"-Button auf der Startseite wird anders angezeigt als im Stylesheet gecodet</li>
<li>:arrow_left: ("zurück") Button beendet Abspielen der aktuellen Audioaufnahme nicht zuverlässig</li>
<li>Wechsel zwischen Gemälden lässt mehrere Audioaufnahmen gleichzeitig abspielen</li>
<ul><li>Anschließend funktioniert die Website gar nicht mehr</li></ul>
<li>Wenn beim Gemälde ganz nach unten gescrollt wird, ist überlagert der Play/Pause Button das Lautsprecher Icon der Ausstellungsgeschichte (nur bei bestimmten IOS-Geräten)</li>
</ul>
<li>Bei der Audioaufnahme "Material/Technik" wird "Malerei/Technik" gesagt</li>
<li>Nutzer kann in Bild des Gemäldes rein zoomen, allerdings nur, während dieser am Sliden ist</li>
<li>Wenn Audioaufnahme bei Öffnen der Seite nicht automatisch startet (Bug bereits identifiziert und in Bearbeitung) funktioniert der Pause/Play Button nicht richtig</li>
<li>Nach gewisser Zeit (etwa 3 Minuten, muss noch genauer getestet werden), wenn sich das Smartphone im Tastensperre-Modus befindet (vermutlich, wenn das Smartphone in den Standby-Modus wechselt)bricht die Verbindung zum MQTT-Server ab und wird nicht neu hergestellt </li>
<li> Microcontroller brechen in seltenen Fällen nach gewisser Zeit der Inaktivität die Verbindung zum MQTT-Server ab </li>
<li> Während bei der Desktop-App von Mozilla Firefox die Verbindung zum MQTT-Server nicht funktioniert, funktioniert diese bei der mobilen Version des Browsers hervorragend </li>
</ul>

