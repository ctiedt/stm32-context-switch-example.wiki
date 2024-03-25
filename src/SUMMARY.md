# Summary

[Hardware & Toolchain](./setup.md)
- [Motivation: Wozu dient dieses Projekt?](motivation.md)
- [Kernel-Design auf dem Cortex-M4](kernel.md)
- [Clocks & Systemtimer](clocks.md)
- [Thread-Modell & Boot-Prozess](threads.md)
- [Kernel-Task Handler](kernel_task_handler.md)
- [Dispatcher](dispatcher.md)
- [Systemaufrufe](system_calls.md)
- [UART & lange Systemaufrufe](uart.md)
- [Future Work](future_work.md)

```
Kapitel 0: Genutzte Hardware und Tool Setup
- STM32 Board & Toolchain
- Debugger in CLion einrichten
- Nützliche Tools (TeraTerm, GDB console, stlink)Mit Verweis auf embedded Rust book

Kapitel 1: Motivation: Was wollen wir bauen?
- Grobes Ziel: Mehrere Tasks gleichzeitig ausführen, ohne dass sie es merken
- Wie: Preemptive scheduling! (Und Abstraktion der Hardware)
- MVP: Primzahlen berechnen und LED blinken lassen
- Gewünschte Kernel-Features
	- Preemptive Context Switch
	- Systemaufrufe für Hardwarezugriff
	- Unterteilung Kernel-Mode vs. User-Mode

Kapitel 2: Kernel-Design auf dem Cortex-M4
- Interrupt Handling auf Cortex-M4
- NVIC, Prioritäten, Synchronous vs. Asynchronous
- PendSV, Systick, SVCall
- Stacks & Modi (MSP, PSP, Handler, Thread)
- Mapping
	- PendSV -> Dispatcher
	- Systick -> Time Slice
	- SVCall -> Systemaufrufe

Kapitel 6: Clock setup & Systemtimer (Vorgezogen auf Clemens' Anfrage)
- Kurz anreißen wie Clocks funktionieren
- Systick starten
- In Boot-Code integrieren
**Notiz:** Hier könnte man auch erwähnen, wie sich der Systick auf die Performance auswirkt.

Kapitel 3: Thread-Modell erklären & Boot
- Boot im MSP, priv. Thread Mode
- Warum brauchen wir Idle-Thread?
- Problem: Wechsel zu unpriv. Thread nach start des Schedulers
- Task für den Kernel!

Kapitel 4: Kernel-Task Handler
- Läuft im Kernel-Mode
- Arbeitet Queue ab, hier erstmal nur Downgrade-Task
	- CONTROL Register, nPRIV Bit und SPSEL Bit
- Scheduler: Round Robin

Kapitel 5: Dispatcher
- Refresher: Was macht der Dispatcher?
- Ablauf eines Kontextwechsels und Stack-Struktur
- Assembly um Kontext zu speichern
- Aufruf an Kernel-Task Handler
- Assembly um Kontext wieder herzustellen
- EXC_RETURN-Wert
- Priorität für Dispatcher: PendSV muss nach ganz unten

Kapitel 7: Systemaufrufe
- Wie unterscheidet sich das vom normalen Funktionsaufruf?
- Wie werden Parameter codiert?
- `svc` Instruktion mit immediate Byte
- Wrapper um `svc` für schöne Rust-Typen
- SVCall-Handler: Stack Pointer finden (Wdh. von Dispatcher)
- Argumente und Nummer mithilfe von Stackpointer lesen
	- Little-Endian, Thumb-Code
	- Die meisten Details sollten schon im Dispatcher-Kapitel erklärt worden sein
- Rückgabe von Werten über Exception-Frame
- Aufruf 1: Toggle LED (Code noch nicht da, aber nicht komplex)
- Aufruf 2: Start Thread

Kapitel 8: UART & Lange Systemaufrufe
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

Kapitel 9: Future Work
- Mutex mithilfe von atomaren Instruktionen
- MPU für Kernel-Isolation
	- Was macht dann der Idle-Thread mit dem MSP?
- Konfigurierbare Priorität & Deadlines (RT)
- Kernel-Mode Thread (CONTROL Register als Kontext)
- FPU Kontext speichern
```

## Quellen
https://sudonull.com/post/69959-How-to-make-a-context-switch-on-STM32-Embox-Blog
https://web.archive.org/web/20230927022503/https://jeelabs.org/202x/jeeh/pendsvc/
https://interrupt.memfault.com/blog/arm-cortex-m-exceptions-and-nvic#built-in-exceptions
https://www.embeddedrelated.com/showarticle/878.php
