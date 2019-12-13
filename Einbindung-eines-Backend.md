# Wieso braucht dieses Projekt ein Backend?

Da dieses System in der Lage sein soll Informationen über gewünschte Gemälde bereitzustellen, muss es irgendeine Instanz im Hintergrund geben, die diese Informationen zur Verfügung stellt, wie beispielsweise eine Datenbank. Bisher hatten wir es aus Testgründen so gelöst, dass alle diese Informationen inklusive der Audiodateien auf dem Frontend Server lagen und beim aufrufen mitgeladen werden, was jedoch aus Sicht der Performance nicht haltbar ist.

Des Weiteren muss das System im Hintergrund verwalten, welche NFC-Chips ausgeliehen wurden und welche noch zur Verfügung stehen.

Alleine diese zwei Gründe sprechen eindeutig dafür, dass dieses System über eine reine Frontend Anwendung hinausgeht und ein Backend entwickelt werden muss. Welche Anforderungen an dieses gestellt werden, wird im nächsten Kapitel dargestellt.