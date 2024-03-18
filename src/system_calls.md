# Systemaufrufe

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