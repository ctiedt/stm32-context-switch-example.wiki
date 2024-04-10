# Dispatcher

Dieses Kapitel beschreibt den Ablauf eines Kontextwechsels, die Stack-Struktur eines inaktiven Threads und die Interaktion zwischen Rust und Assembly.

## Welche Aufgaben hat der Dispatcher?

Der Dispatcher ist dafür zuständig, zwischen dem aktiven und dem nächsten Thread zu wechseln und dabei den Kontext des ausgewechselten Threads zu speichern und den nächsten wiederherzustellen.
Außerdem wird während des Kontextwechsels die Kernel-Queue abgearbeitet.
Dies geschieht nachdem der zuletzt aktive Thread komplett gespeichert wurde und bevor der nächste Thread ausgewählt und wiederhergstellt wird.
So können Kernel-Tasks beliebige Operationen auf der Liste der Threads durchführen ohne dabei spezielle Vorkehrungen für den zuletzt ausgeführten oder den als nächstes ausgeführten treffen zu müssen.
Insbesondere können zu diesem Zeitpunkt neue Threads erstellt werden, um direkt im nächsten Zeitquantum ausgeführt zu werden, oder bestehende Threads entfernt werden.

## Ablauf: Speichern des Thread-Kontexts

Im aktuelle Zustand gehören zum Zustand eines Threads der Befehlszähler (*program counter*), der Stack-Pointer, Status-, Link- und *general-purpose*-Register.
Diese müssen beim Wechsel aus einem Thread gespeichert und beim wechsel dahin wiederhergestellt werden.
Bei der [Bearbeitung einer Exception](kernel.md#ablauf-einer-exception) wird ein Teil dieser Register automatisch von der Hardware auf dem aktiven Stack gespeichert.
Übrig bleiben R4-R11.
Um beim Wechsel zurück in den Thread in den korrekten Modus auf dem korrekten Stack zurückkehren zu können, muss das Link-Register ebenfalls im Kontext eines Threads gespeichert und wiederhergestellt werden.
Da beim Kontextwechsel direkt auf den Stack-Pointer und CPU-Register zugegriffen wird, muss der Code für die PendSV-Exception genau kontrolliert werden.
Der Rust-Compiler generiert ungewollte Instruktionen um den eigenen Code herum, weshalb hier auf Assembly zurückgegriffen werden muss:

```rust
/// No preamble-code.
#[naked]
/// Do not mangle name to allow startup code to link to it.
#[no_mangle]
/// Disable Rust's own name linter.
#[allow(non_snake_case)]
fn PendSV() {
    /// Raw assembly cannot be checked for Rust's safety guarantees.
    unsafe {
        core::arch::asm!(
        "assembly code",
        options(noreturn),
        )
    };
}
```

Der Dispatcher speichert den Kontext eines Threads direkt auf dessen Stack.
Hierbei muss der zuletzt aktive Stack-Pointer genutzt werden, nicht der im Dispatcher genutzte.
Daher wird zunächst der EXC_RETURN-Wert im Link-Register gelesen um den Herkunfts-Stack zu bestimmen und abhängig davon den zum Speichern genutzten Stack-Pointer zu laden.
Der Dispatcher kann durch andere Exceptions unterbrochen werden, daher muss der Stack-Pointer verschoben werden, wenn der Kontext auf dem Main-Stack gespeichert werden soll.
Am Ende dieser Sequenz enthält R0 den zuletzt genutzten Stack-Pointer:

```rust
    // We store MSP to r0 and PSP to r1 for later use.
    "mrs r0, MSP",
    "mrs r1, PSP",
    // Instruction Synchronization Barrier, necessary according to ARM.
    "isb",

    // 1. Save all registers to stack we came from.
    // We need to store to MSP or PSP depending on bit 2 of LR.
    // If it is set, we are using PSP, otherwise we are using MSP.
    "tst LR, #(1<<2)",
    // Z flag (eq) is set if bit was *not* set.
    "ite eq",
    // If "equal" (eq set, bit 2 not set), we increment SP to make space for saved registers.
    // We save r4-r11 and LR, 9 registers in total, each 4 bytes in size.
    "subeq SP, (4 * 9)",
    // Otherwise, we move PSP into r0, since we will use that to push our registers.
    "movne r0, r1",
    // ISB here to synchronize after write to SP.
    "isb",
```

Anschließend werden Register 4 bis 11 und das Link-Register gespeichert:

```rust
    // Now, we use r0 as index and Store Multiple while Decrementing Before and write the address
    // of the last stored back into r0. This is basically push with r0 instead of SP.
    // Order must match with later loading of those registers as well as stack initialization
    // for new threads.
    "stmdb r0!, {{r4-r11, LR}}",
```

Zuletzt wird der neue Stack-Pointer in die Thread-Struktur geschrieben um den Kontext wieder herstellen zu können.
Dazu wird zunächst die Adresse des Pointers auf den aktuellen Thread geladen, der Wert des Pointers geladen und zuletzt der Stack-Pointer an die entsprechende Adresse geschrieben.
Das Symbol `current` beinhaltet die Adresse des Thread-Pointers:

```rust
    // Finally, we store the new top of stack into the first member of the previous (switched from)
    // thread by loading the location of the pointer to it, dereferencing it to obtain the location
    // of the thread and storing into the first word at that location.
    "ldr r1, ={current}",
    "ldr r1, [r1]",
    "str r0, [r1]",
```

## Aufruf des Kernel-Task Handlers

Nachdem der aktive Kontext gespeichert wurde, ruft der Dispatcher den Kernel-Task Handler auf um die Warteschlange an Befehlen zu bearbeiten.
Dafür wird die [Aufrufkonvention](https://en.wikipedia.org/wiki/Calling_convention) des Rust-Compilers imitiert.
Zuerst werden das Link-Register und der Frame-Pointer[^calling] auf dem Stack abgelegt und ein neuer Frame angelegt.
Danach wird mithilfe der *Branch and Link*-Instruktion die gewünschte Funktion aufgerufen.
Nach dem Aufruf werden Frame-Pointer und Link-Register wiederhergestellt:

```rust
    // 2. Previous thread context has been saved. We can call the kernel_task now.
    // Calling convention was reverse-engineered.
    // Save frame pointer and LR for function call.
    "push {{r7, LR}}",
    // Move frame pointer for easier debugging.
    "mov r7, SP",
    // Call kernel_task.
    "bl {kernel_task}",
    // Restore frame pointer and LR.
    "pop {{r7, LR}}",
```

## Rückkehr in den Thread

Nach der Rückkehr in den Dispatcher aus dem Kernel-Task Handler, wird der nun aktive Thread-Kontext in umgekehrter Reihenfolge zum Speichern wiederhergestellt.
Zuerst wird der Stack-Pointer geladen, ähnlich zum Speichern.
Danach werden die gespeicherten Register geladen und im Falle der Rückkehr auf den Main-Stack der Stack-Pointer wieder verschoben.
Zuletzt kehrt der Dispatcher mit der *Branch and Exchange*-Instruktion zurück in den nächsten Thread.
Hierfür wird der wiederhergestellte EXC_RETURN-Wert im Link-Register genutzt:

```rust
    // 3. Restore registers from next active thread.
    // First, we need to load its stack pointer, similar to the above process.
    "ldr r1, ={current}",
    "ldr r1, [r1]",
    "ldr r0, [r1]",

    // We can safely restore its registers, since it is either PSP (not affected by interrupts
    // during this PendSV handling, or we already made space for it in a previous switch from
    // the thread.
    "ldmia r0!, {{r4-r11, LR}}",

    // Depending on whether we are are returning to a thread on MSP or PSP, we need to set MSP
    // back to its original location, before it was moved to make space.
    "tst LR, #(1<<2)",
    "ite eq",
    // If we came from MSP, we need to load the original SP. It is stored in r0 again.
    "msreq MSP, r0",
    // Otherwise, restore PSP.
    "msrne PSP, r0",
    // ISB again after write to SP.
    "isb",

    // 4. Return to thread.
    "bx LR",
```

## Prioritäten: PendSV ganz unten

- Priorität für Dispatcher: PendSV muss nach ganz unten

Die Funktionsweise des Dispatchers erfordert, dass der Kontextwechsel keine andere Exception unterbricht.
Würde er dies tun, könnten zum Beispiel Exception A auslösen, vom Dispatcher unterbrochen und durch einen anderen Thread ersetzt werden.
Dies hätte mitunter hohe Latenzzeiten als Konsequenz, da der zuvor unterbrochene Thread erst wieder vom Scheduler ausgewählt werden müsste, bevor die Exception bearbeitet werden könnte.
Sollte vor diesem Zeitpunkt Exception A nochmals auslösen, könnte diese zweite Behandlung vor der ersten bearbeitet werden, wodurch zum Beispiel Übertragungen des UARTs in der falschen Reihenfolge stattfinden würden.
Um diesem oder ähnlichen Fällen vorzubeugen, wird der PendSV-Exception die niedrigste Priorität zugewiesen.
Die Cortex-M4 CPU unterstützt 16 verschiedene Prioritätsstufen für Exceptions mit variabler Anzahl an Bits für *group priority* und *subpriority*.
Eine Exception A mit einer kleineren group priority unterbricht eine andere Exception B, wenn B eine größere group priority hat.
Bei gleicher group priority wird B nicht unterbrochen.
Sollten A und B auf ihre Behandlung warten, wird die Exception mit der geringeren subpriority zuerst behandelt.
Bei gleicher subpriority wird die Exception mit der geringeren *IRQ number* zuerst behandelt.
Damit PendSV keine anderen Exceptions unterbrechen kann, wird eine Prioritätsstufe von 15 zugewiesen.
Im selben Abschnitt werden den SVCall- und SysTick-Exceptions ebenfalls ihre Prioritäten zugewiesen.
Damit während der Behandlung eines Systemaufrufs der aufrufende Thread nicht gewechselt wird, hat die SVCall-Exception dieselbe oder höhere Priorität wie PendSV.
Da PendSV keinen Gebrauch von Systemaufrufen macht, wird dieselbe Stufe gewählt.
Zuletzt erhält der System-Timer eine leicht höhere Priorität als der SVCall, damit nach der Behandlung eines langes Systemaufrufs (welcher nicht über einen Kernel-Task realisiert wird) der aufrufende Thread unterbrochen werden kann und ein anderer Thread ausgewählt wird.
Dies geschieht vor dem Start des System-Timers:

```rust

/// Set priority levels of core exceptions. Lower number => higher priority.
let mut scb = cp.SCB;
unsafe {
    /// PendSV must have lowest priority to ensure it is the first exception on the stack.
    /// This way, the dispatcher (running in PendSV and performing a context switch) can be certain
    /// that it it not interrupting another exception or interrupt and corrupt its stack.
    /// Otherwise, we could switch away during an interrupt and block it until we switch back.
    scb.set_priority(SystemHandler::PendSV, 15);
    /// Next, SVCall. It serves as a ways to enter kernel mode and make system calls.
    /// Its priority is the same as PendSV so that the currently active thread (or the next) does
    /// not change during handling of a system call.
    /// Setting it to a higher priority would allow the dispatcher to make system calls.
    scb.set_priority(SystemHandler::SVCall, 15);
    /// Finally, SysTick. It fires periodically and requests PendSV to run after it returns.
    /// Its priority is higher than that of SVCall to allow long running system calls to finish
    /// but then switch to another thread.
    scb.set_priority(SystemHandler::SysTick, 14);
}
```



## Fußnoten

[^calling]: Register 7 dient vermutlich als Frame-Pointer in der genutzten Toolchain.
Der Funktionsaufruf wurde mithilfe des [Compiler Explorers](https://godbolt.org/) reverse-engineered.
Möglicherweise funktioniert der Aufruf ohne `mov r7, SP`, diese Variante führte jedoch zu unleserlichen Stack-Traces im Debugger.