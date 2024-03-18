# UART & lange Systemaufrufe

- Was ist ein UART?
- Naiver Ansatz: Alle Daten im Systemaufruf kopieren
	- Langsam, blockiert System
- Besser: Ringbuffer mit Interrupt, Im Systemaufruf so viel kopieren wie nur geht
	- Auch langsam, aber besser
	- System blockiert trotzdem bei leerem Puffer
- Am besten: Ringbuffer mit Interrupt aber Kopieren als Kernel-Task mit maximaler Länge pro Wechsel
	- Threads blockieren mithilfe von Flag
	- Scheduler anpassen
	- Kernel-Task Write
- Problem: UART Interrupt hat höhere Priorität als Dispatcher, kann also unterbrechen
	- Schreiben während man ließt: keine Gute Idee!
	- UART Interrupt abschalten während wir kopieren
	- Transmission neu starten nach Kopie