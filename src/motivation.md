# Motivation: Wozu dient dieses Projekt?

Dieses Projekt dient dazu, einen Bruchteil geläufiger OS Konzepte auf einem Mikrocontroller zu implementieren und als Lehrmaterial zu dienen.
Aufgrund der hohen Komplexität von Desktop-Platformen wie x86, wurde für die Implementation ein ARM-Mikrocontroller verwendet und die Menge an Features reduziert auf ein Minimum.
Der hier beschriebene Kernel nutzt präemptives Scheduling um die Ausführung von zwei oder mehr Prozessen auf demselben Mikrocontroller zu ermöglichen, ohne, dass diese direkten Zugriff auf die Hardware benötigen oder besondere Vorkehrungen treffen müssen, um einander nicht zu blockieren.
Um eine bessere Isolation zu gewährleisten implementiert der Kernel sowohl Systemaufrufe zur Kommunikation mit der Peripherie des Mikrocontrollers als auch eine (bislang unvollständige) Trennung zwischen Kernel-Modus und User-Modus.

Nicht behandelt werden Dateisysteme, Netzwerke, virtueller Speicher und die Ausführung auf mehreren CPU-Kernen.

Im Projekt enthalten ist ebenfalls ein minimales Beispiel zweier konkurrent[^1] ausgeführter Prozesse:
Prozess 1 startet einen weiteren Prozess (#2) und fängt dann an, Primzahlen zu berechnen und über die serielle Schnittstelle auszugeben.
Prozess 2 lässt dauerhaft die eingebaute LED blinken mit gleichbleibender Frequenz.

Beide Programme sind nicht kooperativ geschrieben, warten also nicht auf den jeweils anderen Prozess sondern nutzen alle ihnen zugeschriebene CPU-Zeit aus.
Dies soll den Worst-Case simulieren, welchen es abzufangen gilt.

[^1]: Da der genutze Mikrocontroller nur eine CPU besitzt, ist eine "echte" parallele Ausführung nicht möglich. Beide Prozesse erhalten stattdessen im schnellen Wechsel ein Zeitquantum um die Illusion zu erwecken, dass beide gleichzeitig laufen.
