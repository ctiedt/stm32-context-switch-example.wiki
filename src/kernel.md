# Kernel-Design

Diese Kapitel beschreibt die genaueren Details des Kernels und seiner Umsetzung auf der Cortex-M4 CPU.
Es werden die Nutzung der verschiedenen CPU-Modi, die Behandlung von Interrupts und eine Übersicht des Kernels beschrieben.


## Stacks & CPU-Modi

Die Cortex-M4 CPU unterstützt zwei Privilegierungsstufen: während *privilegierter* Ausführung darf auf alle Register und Instruktionen zugegriffen werden, im *unprivilegierten* Zustand dürfen zum Beispiel keine Interrupt-Prioritäten gesetzt werden.
Um die Trennung zwischen Kernel- und User-Mode zu erleichtern, hat der Prozessor zwei Stack-Pointer: den *Main Stack Pointer (MSP)* und den *Process Stack Pointer (PSP)*.
Die CPU kann in zwei Modi agieren: im *Handler mode* wird der MSP genutzt und Code ist privilegiert. Im *Thread mode* kann auch der PSP genutzt werden und die unprivilegierte Ausführung ist möglich.

Der Kernel läuft größtenteils im Handler-Modus, daher nennen wir diesen in dieser Dokumentation auch *Kernel-Modus*.
Normale Nutzerprogramme werden im unprivilegierten Thread-Modus auf dem Process-Stack ausgeführt, genannt *User-Modus*.
Nach dem Reset wird das Programm im privilegierten Thread-Modus auf dem Main Stack ausgeführt, in dieser Dokumentation *Boot-Modus* genannt.
Zuletzt gibt es noch einen speziellen Thread, welcher vom Kernel als Ausweichoption genutzt wird. 
Dieser läuft im unprivilegierten Thread-Modus auf dem Main-Stack und wird *Idle-Modus* genannt.

| Name   | Stack   | Modus   | Privilegien   |
| ------ | ------- | ------- | ------------- |
| Boot   | Main    | Thread  | Alle          |
| Idle   | Main    | Thread  | Eingeschränkt |
| Kernel | Main    | Handler | Alle          |
| User   | Process | Thread  | Eingeschränkt |



## Cortex-M4 Exception Handling

Ein sehr verbreitetes Muster in eingebetteten Systemen ist die Kommunikation mit Hardware über [Interrupts](https://en.wikipedia.org/wiki/Interrupt): Anfragen an den Prozessor, die Ausführung zu unterbrechen und an eine andere Stelle im Programm zu springen.
Die Cortex-M4 CPU besitzt einen Nested Vector Interrupt Controller (NVIC), welcher es ermöglicht verschiedene Prioritätsstufen festzulegen und so zeitkritische Aufgaben rechtzeitig zu erledigen oder gewisse Annahmen über den Zustand der CPU in einem Interrupt zu treffen.
Die CPU selbst nutzt Exceptions[^exceptions], um Softwarefehler, den Ablauf des Systemtimers und andere Zustände zu signalisieren.
Es gibt zwei Arten von Exceptions: *synchrone* Exceptions werden sofort bearbeitet, sobald sie angefragt werden.
Sollte eine solche Exception ausgelöst werden, während eine andere mit derselben Priorität aktiv ist, kann es zu einem HardFault kommen[^hardfault].
Bei der Behandlung von *asynchronen* Exceptions darf der Prozessor noch weitere Instruktionen ausführen, bevor der entsprechende Exception Handler ausgeführt wird.

Für den Kernel relevant sind die folgenden Exceptions:
- *SVCall:* Synchron ausgelöst durch die `svc`-Instruktion. Diese Exception wird genutzt um [Systemaufrufe](system_calls.md) zu implementieren.
- *PendSV:* Asynchron durch das Setzen eines Bits ausgelöst. Der Kernel nutzt diese Exception um den Dispatcher auszuführen.
- *SysTick:* Vom System-Timer ausgelöst. Der Kernel stößt hiermit den nächsten Kontextwechsel über PendSV an.

Außerdem wird die *Hard Fault*-Exception genutzt, um Fehler während der Bearbeitung einer anderen Exception oder eines Interrupts über die serielle Schnittstelle zu melden.
Alle Exceptions werden im Handler-Modus behandelt.


## Ablauf einer Exception

Nachdem eine Exception ausgelöst wurde, gilt diese als *pending*.
Ist ihre Priorität höher als die des aktuell ausgeführten Codes, unterbricht die CPU diesen und beginnt mit der Behandlung der neuen Exception.
Dazu wird zunächst ein *Exception frame* auf dem **aktuell genutzten** Stack erzeugt.
Dieser besteht aus den Registern *R0, R1, R2, R3, R12, LR, PC* und dem Statusregister *xPSR* sowie ein optionaler Platzhalter um den Stack-Pointer auf 8 Bytes zu runden.
Wird die Floating Point Unit genutzt, werden deren Register ebenfalls auf dem Stack abgelegt.

![Ein Diagramm der möglichen Exception-Frames](assets/exception_frame.png)

Gleichzeitig dazu wird ein Wert in das *Link Register (LR)* geladen, welcher den unterbrochenen Kontext beschreibt.
Nachdem die Exception behandelt wurde, muss ein Sprung (`bx LR`) ausgeführt werden.
Dieser wird in der Dokumentation[^pm0214] als *EXC_RETURN* bezeichnet und kann 6 verschiedene Werte annehmen.

| EXC_RETURN | Beschreibung                                                              |
| ---------- | ------------------------------------------------------------------------- |
| 0xFFFFFFF1 | Rückkehr in den Handler-Modus mit MSP, FP Register nicht wiederherstellen |
| 0xFFFFFFF9 | Rückkehr in den Thread-Modus mit MSP, FP Register nicht wiederherstellen  |
| 0xFFFFFFFD | Rückkehr in den Thread-Modus mit PSP, FP Register nicht wiederherstellen  |
| 0xFFFFFFE1 | Rückkehr in den Handler-Modus mit MSP, FP Register wiederherstellen       |
| 0xFFFFFFE9 | Rückkehr in den Thread-Modus mit MSP, FP Register wiederherstellen        |
| 0xFFFFFFED | Rückkehr in den Thread-Modus mit PSP, FP Register wiederherstellen        |

Die untersten 5 Bits haben also folgende Bedeutung:

| Bit | Bedeutung                         |
| --- | --------------------------------- |
| 2   | 0: Main Stack, 1: Process Stack   |
| 3   | 0: Handler-Modus, 1: Thread-Modus |
| 4   | 0: FPU aktiv, 1: FPU inaktiv      |

**Wichtig:** Es kann nicht in den Handler-Modus auf dem Process-Stack zurückgekehrt werden.
Wird dies versucht, wird ein Hard Fault ausgelöst.
Ebenso kann man nicht in den Handler-Modus zurückwechseln, wenn *xPSR* einen Wert enthält, der keine aktive Exception beschreibt.
In beiden Fällen wird als Grund im Hard Fault eine Fehlerhafte Rücksprungadresse genannt (INVPC Bit).
Dieses Verhalten bedeutet insbesondere, dass Threads nicht im Kernel-Modus laufen können.


## Überblick über den Kernel

Der zentrale Bestandteil des Kernels ist der Dispatcher, welcher auch wichtige Kernel-Aufgaben ausführt in einem privilegierten Kontext.
Er wird druch den System-Timer und durch Systemaufrufe ausgelöst.
Aufgaben, welche im Kernel-Modus stattfinden müssen, werden in die Kernel-Queue eingefügt.
Der Dispatcher wechselt zwischen Applikations- und Idle-Thread, wobei letzterer nur dann läuft, wenn kein anderer Thread lauffähig ist.

![Ein Überblick über die Struktur des Kernels](assets/kernel_overview.png)


## Nützliche Links

- Das [Cortex-M4 Technical Reference Manual](https://developer.arm.com/documentation/ddi0439/b) von Arm enthält Informationen über die CPU und die Darstellung von Instruktionen im Thumb-Format.
- Die Artikel [ARM Cortex-M RTOS Context Switching](https://interrupt.memfault.com/blog/cortex-m-rtos-context-switching) und [A Practical guide to ARM Cortex-M Exception Handling](https://interrupt.memfault.com/blog/arm-cortex-m-exceptions-and-nvic) von Chris Coleman geben einen Einblick in bestehende Kernel für die CPU und die Architektur und die Behandlung von Exceptions auf der Cortex-M4 CPU.
Der Artikel [How to debug a HardFault on an ARM Cortex-M MCU](https://interrupt.memfault.com/blog/cortex-m-hardfault-debug), ebenfalls von Chris Coleman, kann die Fehlersuche bei Hard Faults erleichtern.


## Bildquellen

- Diagramm der Exception-Frames: [PM0214: STM32 Cortex®-M4 MCUs and MPUs programming manual](https://www.st.com/resource/en/programming_manual/pm0214-stm32-cortexm4-mcus-and-mpus-programming-manual-stmicroelectronics.pdf)


## Fußnoten

[^exceptions]: In der Dokumentation für die CPU wird der Name "Exception" genutzt, um Unterbrechungen des normalen Programmablaufs zu bezeichnen.
Exceptions, die von der Peripherie ausgelöst werden, erhalten die Bezeichnung "Interrupt".
Um mögliche Missverständnisse zu vermeiden, nutzt dieses Dokument dieselben Bezeichnungen für die Quelle einer Exception.
Die Behandlung eines Interrupts entspricht dem einer Exception.

[^hardfault]: Dieses Verhalten ist besonders relevant sobald Systemaufrufe implementiert werden.
Diese können selbst keine Systemaufrufe tätigen.
