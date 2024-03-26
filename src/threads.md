# Boot-Prozess & Thread-Modell

Dieses Kapitel befasst sich mit dem Ablauf des Boot-Prozesses und dem Multithreading-Modell des Kernels.

## Boot im privilegierten Thread-Modus

Wie bereits in [vorherigen Kapiteln](kernel.md) beschrieben, startet der Prozessor nach dem Reset im privilegierten Thread-Modus auf dem Main-Stack.
Dieser Modus hat vollen Zugriff auf die Hardware, unter anderem den System-Timer und notwendigerweise auch auf den Main-Stack.
Da der System-Timer zur Unterbrechung des laufenden Threads genutzt wird und der Main-Stack vom Kernel verwendet wird, stellt dies ein Sicherheitsrisiko dar.
Schlecht oder bösartig geschriebene Applikationen könnten den [Kernel umgehen](https://en.wikipedia.org/wiki/Return-oriented_programming) und ihre eigene Laufzeit verlängern oder gar kritische Invarianten verletzen[^threats].

Um sich gegen derartige Zugriffe zu schützen, versetzt der Kernel den Thread-Modus in den unprivilegierten Zustand und erzwingt die Nutzung des Process-Stacks (User-Mode).
Dieser Wechsel bring jedoch ein weiteres Problem mit sich:
Der Wechsel in den unprivilegierten Modus und des Stacks erfolgt über das *CONTROL* Register im Prozessor.
Dieses kann nur im privilegierten Modus geschrieben werden.
Nachdem der Prozessor in den User-Modus geschaltet wurde, kann aber der [System-Timer](clocks.md#system-timer) nicht mehr konfiguriert werden.
Dieser muss also vor dem Wechsel gestartet werden.
Ist dieser jedoch einmal gestartet, kann die SysTick-Exception zu jedem Zeitpunkt auslösen und einen Kontextwechsel anstoßen.
Möglicherweise geschieht dies noch vor dem Wechsel in den User-Mode.
In diesem Fall könnte aus Versehen Applikations-Code ausgeführt werden, was wiederum ein Sicherheitsrisiko darstellt.

Der System-Timer muss vor dem "Downgrade" gestartet werden aber dieses muss vor dem ersten Wechsel zur Nutzer-Applikation ausgeführt werden.
Der Kernel nutzt hierfür eine Warteschlange an Aufgaben, welche während eines Kontextwechsels abgearbeitet werden.
Der genaue [Ablauf eines Kontextwechsels](dispatcher.md) und die Bearbeitung von [Kernel-Tasks](kernel_task_handler.md) werden in späteren Kapiteln im Detail erläutert.
Für den Boot-Prozess ist nur die Existenz dieses Mechanismus relevant.

## Thread-Modell

Um mehrere Aufgaben gleichzeitig auszuführen, unterstützt der Kernel die Ausführung auf mehreren Threads.
Es wird keine Isolation zwischen Threads erzwungen, daher können alle Threads auf dieselben Speicherbereiche zugreifen.
Jeder Thread besitzt einen eigenen Stack und kann unabhängig von anderen Threads blockiert werden, zum Beispiel um auf eine Übertragung über die serielle Schnittstelle zu warten.
Alle Threads werden im User-Mode ausgeführt.

Alle Threads werden gleich priorisiert bei der Wahl des nächsten ausführbaren Threads.
Der Scheduler wählt nach dem [Round Robin-Verfahren](https://en.wikipedia.org/wiki/Round-robin_scheduling) den nächsten Thread aus der Liste der lauffähigen Threads.
Die Reihenfolge hierbei entspricht der umgekehrten Reihenfolge beim Start des Threads.
Started Thread A also Threads B und danach C, wird nach Thread C zuerst Thread B genommen, bevor Thread A wieder laufen darf.
Dabei werden blockierte Threads übersprungen und beim Erreichen des Listenendes erneut am Anfang begonnen.
Intern wird die Liste von Threads als [einfach verkettete Liste](https://en.wikipedia.org/wiki/Linked_list) dargestellt.

Um den Dispatcher möglichst simpel zu gestalten, geht dieser davon aus, nach dem Aufruf des Schedulers garantiert in einen lauffähigen Thread zurückkehren zu können.
Demnach muss der Scheduler in allen Fällen einen lauffähigen Thread finden.
Sollten alle Nutzer-Thread blockiert sein, wird ein spezieller *Idle-Thread* gewählt.
Dieser läuft in einer Endlosschleife und wartet somit den nächsten Kontextwechsel ab.
Der Idle-Thread dient auch dazu, beim ersten Kontextwechsel aus dem Boot-Modus einen validen Speicherort für den Kontext zu liefern.
Diese Entscheidung vereinfacht ebenfalls den Dispatcher.

Somit verläuft der Boot-Prozess wie folgt:
1. Der Takt und die Peripherie werden konfiguriert.
2. Die Kernel-Strukturen für den ersten Nutzer-Thread und den Idle-Thread werden erstellt.
3. Der "Downgrade"-Task wird in die Warteschlange eingefügt.
4. Der System-Timer wird gestartet und die Exception eingeschaltet.
5. Eine Endlosschleife wird betreten. Dieser Kontext wird nach dem ersten Kontextwechsel zum Idle-Thread.
6. Der System-Timer löst den ersten Kontextwechsel aus.
7. Der Nutzer-Thread wird gewählt und ausgeführt.

## Fußnoten

[^threats]: Bösartige Angriffe sind für dieses spezifische Projekt von geringerer Bedeutung, da auch der Applikations-Code in Quellform vorliegt und somit geprüft werden kann.
Dennoch kann es durch Programmierfehler dazu kommen, dass in die falschen Speicherbereiche geschrieben wird.
Der Kernel legt also den Grundstein, um weitere Gegenmaßnahmen zu ermöglichen, auch wenn diese noch implementiert werden müssen.
