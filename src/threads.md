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


## Stack-Struktur eines neuen Threads

Der Dispatcher erwartet bei der Rückkehr in einen Thread ein bestimmtes Layout des Stacks.
Beim Einfügen eines Threads wird diese Struktur imitiert.
Die entsprechende Funktion nimmt eine veränderbare [Slice](https://doc.rust-lang.org/book/ch04-03-slices.html) von `u32` entgegen und gibt bei Erfolg den neuen Stack-Pointer zurück.
Es ist zu beachten, dass der Stack auf den Anfang des Adressraums zu wächst:

```rust
/// Initialize a new stack to switch to and execute the entry function.
/// Returns the new top of stack on success and `None` on misalignment.
fn initialize_stack(stack: &mut [u32], entry: fn() -> !) -> Option<*mut u32> {
    /// CPU uses a full descending stack, so SP points to last pushed element.
    /// This stack is empty, so `top` points just past end initially.
    let mut top = stack.as_mut_ptr_range().end;

    todo!("initialize exception frame")
}
```

Zunächst wird sichergestellt, dass der übergebene Stack-Pointer auf ein Vielfaches von 4 Bytes ausgerichtet ist.
Wie bereits im Kapitel zum Kernel-Design gezeigt, wird der Stack-Pointer entweder auf ein Vielfaches von 4 oder 8 Bytes ausgerichtet bevor der Exception-Frame auf den Stack gelegt wird.
Somit muss der ursprüngliche Stack-Pointer mindestens auf 4 Bytes ausgerichtet sein.
Danach wird die entsprechende Ausrichtung erzwungen:

```rust
    /// Stack pointer needs to be 4-byte aligned to work at all.
    if (top as u32 % 4) != 0 {
        return None;
    }

    /// Dispatcher requires a valid exception frame to return from,
    /// which needs an 8-byte aligned stack pointer.
    let alignment_bytes = (top as u32) % 8;
    let alignment_required = alignment_bytes != 0;
    if !alignment_required {
        top = top.wrapping_sub(1);
    }
```

Der erste Wert des Exception-Frames ist der Wert des Statusregister, `xPSR`.
Hierbei handelt es sich um eine Kombination von *Application Program Status Register (APSR)*, *Interrupt Program Status Register (IPSR)* und *Execution Program Status Register (EPSR)*:

![Ein Bild der drei Statusregister und ihrer Kombination](assets/psr.png)

Bei der Rückkehr aus dem Dispatcher wird das Statusregister mit dem Wert von `xPSR` geladen.
Bei einer Rückkehr in den Thread-Modus muss der Wert des *ISR_NUMBER*-Felds gleich 0 sein.
Ein anderer Wert löst einen Hard-Fault mit einem gesetzten *INVPC*-Bit aus.

Bit 9 wird in der [Dokumentation](file:///C:/Users/Philipp/Downloads/pm0214-stm32-cortexm4-mcus-and-mpus-programming-manual-stmicroelectronics.pdf) des Statusregisters als *reserved* angegeben, die Bit-Definitionen des *Configuration and control register*s geben jedoch Aufschluss über seine Bedeutung:

![Das STKALIGN Bit des CCR wird durch Bit 9 des xPSR-Werts auf dem Stack bestimmt](assets/stkalign.png)

Entsprechend der initialen Ausrichtung des Stacks muss dieses Bit im `xPSR`-Wert gesetzt werden.

Zuletzt muss Bit 24 auf 1 gesetzt werden, es bestimmt ob der Prozessor sich im Thumb-Modus befindet oder nicht.
Alle anderen Bits des Statusregisters werden auf 0 initialisiert.
Dies sind insbesondere die [*Condition flags*](https://community.arm.com/arm-community-blogs/b/architectures-and-processors-blog/posts/condition-codes-1-condition-flags-and-codes) und Bits für unterbrechbare Instruktionen und bedingte Ausführung:


```rust
    const STKALIGN: u32 = 1 << 9;
    const THUMB_MODE: u32 = 1 << 24;
    let stack_alignment_bit = if alignment_required { 0 } else { STKALIGN };
    let xpsr = THUMB_MODE | stack_alignment_bit;
```

Anschließend wird der `xPSR`-Wert auf den neuen Stack gelegt.
Ein Macro wird verwendet um den Stack einfacher zu manipulieren.


```rust
    /// Helper to modify stack.
    macro_rules! push {
        ($value:expr) => { unsafe{ top = top.wrapping_sub(1); *top = $value; } };
        ($first:expr $( , $rest:expr )*) => { push!($first); $( push!($rest); )* };
    }

    /// Bottom of stack needs to be a valid exception frame.
    /// Initial xPSR value.
    push!(xpsr);
```

Nach dem `xPSR`-Wert wird die Rücksprungadresse auf den Stack gelegt.
Im Thumb-Modus muss das *least siginificant bit* der Adresse 1 sein.
Der Compiler macht dies automatisch.
Nachfolgend steht das Link-Register des unterbrochenen Threads.
Es wird vom Thread-Code gefordert, niemals zurückzukehren.
Sollte durch einen Programmierfehler dennoch ein Rücksprung stattfinden, wird der Wert des Link-Registers auf eine ungültige Adresse gesetzt, damit ein Rücksprung zumindest einen Fehler auslöst.
Anschließend wird den Registern R12 und R0-R3 ihre jeweilige Nummer zugewiesen.
So lässt sich der Kontextwechsel im Debugger leichter verfolgen:

```rust
    /// Return address, use entry point of thread.
    push!(entry as u32);
    /// Link Register for [entry] to use for return.
    /// Set to an invalid address to cause a fault if it does, to aid debugging.
    push!(0xffffffff);
    /// R12, R3-R0
    push!(12, 3, 2, 1, 0);
```

Zuletzt werden noch die Register R4-R11 auf dieselbe Weise initialisiert und der EXC_RETURN Wert um aus dem Dispatcher in den Thread zurückzukehren auf den Stack gelegt:

```rust
    /// The remaining registers also need to be saved, they should be in ascending order from
    /// SP forwards to allow a single instruction to push/pop them.
    /// Link Register with value for Thread mode on PSP without FPU.
    push!(0xFFFFFFFD);
    /// R11-R4
    push!(11, 10, 9, 8, 7, 6, 5, 4);
```

Damit ist der Stack komplett initialisiert und kann im Dispatcher als valider Kontext genutzt werden.


## Fußnoten

[^threats]: Bösartige Angriffe sind für dieses spezifische Projekt von geringerer Bedeutung, da auch der Applikations-Code in Quellform vorliegt und somit geprüft werden kann.
Dennoch kann es durch Programmierfehler dazu kommen, dass in die falschen Speicherbereiche geschrieben wird.
Der Kernel legt also den Grundstein, um weitere Gegenmaßnahmen zu ermöglichen, auch wenn diese noch implementiert werden müssen.
