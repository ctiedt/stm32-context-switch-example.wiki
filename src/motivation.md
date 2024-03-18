# Motivation: Wozu dient dieses Projekt?

- Grobes Ziel: Mehrere Tasks gleichzeitig ausführen, ohne dass sie es merken
- Wie: Preemptive scheduling! (Und Abstraktion der Hardware)
- MVP: Primzahlen berechnen und LED blinken lassen
- Gewünschte Kernel-Features
	- Preemptive Context Switch
	- Systemaufrufe für Hardwarezugriff
	- Unterteilung Kernel-Mode vs. User-Mode