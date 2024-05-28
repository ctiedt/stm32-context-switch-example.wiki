# UART & lange Systemaufrufe

Dieses Kapitel betrachtet einen bestimmten Systemaufruf genauer: Write.
Dieser Aufruf versendet einen String über die serielle Schnittstelle (UART) und stellt den Kernel vor ein besonderes Problem: 
Langanhaltende Systemaufrufe effizient und fair ausführen.

## Was ist ein UART?

Die Implementation des Write-Systemaufrufs ist schwieriger als andere, unter anderem wegen der angesteuerten Hardware:
Der Universal Asynchronous Receiver Transmitter des genutzten STM32-Mikrocontrollers versendet einzelne Bytes, welche in ein Datenregister[^mmio] geschrieben werden.
Software kann entweder wiederholt prüfen, ob neue Daten versendet werden können oder ein Interrupt nutzen, um nach jeder Übertragung benachrichtigt zu werden.
Der Write-Systemaufruf muss die zu versendenden Daten in das Datenregister des UARTs schreiben und darf dabei keine aktuell laufende Übertragung unterbrechen, indem zu früh neue Daten geschrieben werden.

## Fairness

Der Kernel verspricht eine faire Ausführung aller Threads.
Dies wird im normalen Betrieb mithilfe des Zeitquantums bestimmt durch den Systemtimer umgesetzt.
Hierdurch können Threads unterbrochen und ausgewechselt werden, befindet sich der Prozessor aber im Kernel-Modus, kann dieser nicht präemptiv unterbrochen werden.
Da der Zugriff auf Hardware - in diesem Fall die Serielle Schnittstelle - aber nur dem Kernel erlaubt ist, muss ein anderer Mechanismus genutzt werden, damit Threads welche den UART nutzen nicht künstlich bevorzugt werden.

## Ansatz #1: Alle Daten im Aufruf kopieren

Ein erster, naiver Ansatz ist es, alle Daten innerhalb des Systemaufrufs in das Datenregister zu schreiben und jeweils die Übertragung des letzten Bytes abzuwarten, bevor das nächste geschrieben wird.
Bei einer Übertragungsrate von 9600 [Baud](https://en.wikipedia.org/wiki/Baud) und einem CPU-Takt von 8 MHz verbringt die CPU so den Großteil der Zeit damit, auf die Übertragung zu warten.
Da der Systemaufruf selbst im Kernel-Modus läuft, kann auch kein anderer Thread während dieser Wartezeit laufen.
So könnte ein Thread, welcher viele Daten über den UART schickt, alle anderen Threads im System effektiv blockieren.
Der Kernel ist somit nicht fair.

## Ansatz #2: Puffer im Aufruf befüllen

Ein zweiter Ansatz ist es, einen Puffer im Kernel zu befüllen und innerhalb eines Interrupts das nächste Byte aus diesem Puffer zu lesen und in das Datenregister zu schreiben.
Dieser Ansatz hat den Vorteil, dass bei einer langsamen Übertragungsrate weniger Zeit im Systemaufruf verbracht wird, da alle Daten direkt in den Puffer geschrieben werden, statt auf die Übertragung zu warten.
Wenn der Puffer voll ist, muss der Kernel jedoch wieder auf die nächste Übertragung warten, bevor das nächste Byte in den Puffer geschrieben werden darf.
Andere Threads müssen somit noch immer auf den schreibenden Thread warten.
Auch wenn das Kopieren der Daten in einen Kernel-Task (WriteTx) umgewandelt und während des Kontextwechsels ausgeführt wird, beeinträchtigt ein sendender Thread alle anderen Threads im System.

## Ansatz #3: Kernel-Task mit frühzeitigem Abbruch bei vollem Puffer

In Tests erwies sich ein dritter Ansatz als performanteste Lösung:
Der Write-Systemaufruf blockiert zunächst den aktuell laufenden Thread und legt dann einen neuen Kernel-Task an, welcher versucht so viele Daten wie möglich in den Puffer zu kopieren und danach den Thread wieder als lauffähig markiert.
Der Aufruf gibt in jedem Fall (außer bei voller Task-Queue) ein positives Ergebnis mit der Anzahl der geschriebenen Bytes zurück.
Es wird damit zur Aufgabe des Aufrufers, den Aufruf zu wiederholen, bis alle Daten versendet wurden.
Der Kernel gibt keine Garantie, dass eine Übertragung nicht von anderen Threads unterbrochen wird, dafür kann ein einzelner Thread den Kernel nun nicht mehr mit Schreibanfragen überlasten.

## Problem: Race-Conditions im UART-Interrupt 

Die Nutzung eines Puffers stellt ein Problem dar, welches gegen eine der Grundannahmen des Kernels verstößt:
Der Kernel unterbricht sich nicht selbst und nur er darf auf interne Strukturen zugreifen.
Um zu allen möglichen Zeitpunkten möglichst schnell den Puffer zu leeren, hat das Interrupt des UARTs eine höhere Priorität als der Dispatcher und kann diesen demnach unterbrechen.
Innerhalb des UART-Interrupts muss auf den Puffer zugegriffen werden, um das nächste Byte zu versenden.
Sollte der Kernel in diesem Moment neue Daten einfügen, entsteht so eine Race-Condition.
Es gilt den Puffer vor gleichzeitigen Zugriffen zu schützen.
Eine Einschränkung hierbei ist, dass das Interrupt nicht auf ein Mutex oder ähnliche Primitiven warten kann, da im Interrupt der Code, welcher eine solches Primitiv freigeben könnte, unterbrochen wurde und erst wieder nach Rückkehr aus dem Interrupt laufen darf.
Eine Lösung wäre ein nicht-blockierender Algorithmus[^non-blocking], eine noch einfachere Lösung ist es jedoch, das Interrupt kurzzeitig zu blockieren während auf den Puffer geschrieben wird:

```rust
	// We need to disable our interrupt to safely access the queue.
	disable_tx_interrupt();
	
	/// Append to buffer here.

	// Start transmission and re-enable interrupt.
	send_next(tx);
	enable_tx_interrupt();
	Ok(())
```

Dabei muss darauf geachtet werden, die nächste Übertragung anschließend wieder anzustoßen, sollte die letzte während des Kopiervorgangs vollendet worden sein oder aktuell keine Übertragung stattfinden.
  
## Probleme: Lange Aufrufe senken performance

Wie bereits beschrieben, kopiert der Kernel nur so viele Daten, wie gerade in den Puffer passen und versucht nicht, im nächsten Kontextwechsel mehr Daten zu senden.
Eine solche Implementierung war eine ursprüngliche Motivation hinter dem Kernel-Task, erwies sich jedoch als zu unfair:
Änderungen an der Größe des Puffers, der Länge des Zeitquantums und der gesendeten Datenmenge hatten Einfluss auf andere Threads.
Möglicherweise könnte die Nutzung von [Direkt Memory Access](https://en.wikipedia.org/wiki/Direct_memory_access) den Kernel entlasten, dies konnte jedoch nicht getestet werden, da die Unterstützung im `stm32f4xx_hal`-Crate noch nicht ausgereift genug war zum Zeitpunkt dieser Tests.

[^mmio]: [Memory Mapped I/O](https://de.wikipedia.org/wiki/Memory_Mapped_I/O) wird auf dem STM32 genutzt, um Hardwareregister als Speicheradresse darzustellen.

[^non-blocking]: Die Cortex-M4 CPU bietet atomare Instruktionen, welche die Implementation einer solchen Datenstruktur erleichtern.
Die genutzte [`heapless`](https://docs.rs/heapless/latest/heapless/index.html) Bibliothek bietet jedoch keine solchen Strukturen.
