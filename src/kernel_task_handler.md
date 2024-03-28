# Kernel-Task Handler

Dieses Kapitel beschreibt die Nutzung einer Warteschlange für kritische und nebenläufige Aufgaben für den Kernel-Mode.

## Kernel-Tasks

Einige Aufgaben benötigen direkten [Zugriff auf die Hardware](uart.md), müssen in einem [Security-Kontext](threads.md#boot-im-privilegierten-thread-modus) ausgeführt werden[^security] oder greifen auf Kernel-Strukturen zu.
Diese Fälle erfordern eine Ausführung im Kernel-Modus.
Der Kernel besitzt hierfür eine Warteschlange an Befehlen, welche während des Kontextwechsels abgearbeitet werden, genannt die *Kernel-Queue*.
Befehle werden in der Reihenfolge bearbeitet, in der sie die Warteschlange betreten und die gesamte Warteschlange muss abgearbeitet werden bevor der Kontextwechsel weiter ausgeführt werden darf.
Aufgaben werden mithilfe eines Rust `enum`s dargestellt und enthalten den gesamten notwendigen Kontext:

```rust
#[derive(Debug)]
pub enum KernelTask {
    /// Switch threads to unprivileged mode.
    LowerThreadPrivileges,
    /// Write data from a buffer to the TX buffer.
    WriteTx {
        /// Arguments array (on stack) of corresponding syscall.
        args: *mut u32,
        /// Total number of bytes to send.
        total: usize,
        /// Number of bytes left to send.
        left: usize,
        /// Start of data.
        data: *const u8,
        /// Task to unblock.
        task: *mut Task,
    },
    /// Start a new Task.
    Spawn {
        /// Handler to call.
        f: fn(),
        /// Start of stack memory.
        stack: *mut u32,
        /// Size of provided stack.
        stack_size: usize,
    },
    /// Unblock a Task from running.
    Unblock(*mut Task),
}
```

Die Warteschlange wird durch eine `Queue` aus dem [`heapless`](https://docs.rs/heapless/latest/heapless/) Crate realisiert um keinen dynamischen Speicher zu benutzen:

```rust
use heapless::spsc::Queue;

/// How many tasks may be queued for execution in kernel mode.
const KERNEL_TASK_COUNT: usize = 16;
/// Queue of tasks to run in kernel mode.
static mut KERNEL_TASK_QUEUE: Queue<KernelTask, KERNEL_TASK_COUNT> = Queue::new();
```

Der Kernel unterstützt die folgenden Tasks:
1. "Downgrade"-Task: Versetzt den Thread-Modus den unprivilegierten Modus.
2. Senden-Task: Sendet Daten über die serielle Schnittstelle.
3. Spawn-Task: Startet einen neuen Thread.
4. Unblock-Task: Markiert einen blockierten Thread wieder als lauffähig.

Bei der Abarbeitung eines Tasks kann es dazu kommen, dass dieser nicht vollendet werden konnte.
In diesem Fall kann ein neuer Task an die Warteschlange angehängt werden nachdem alle aktuell darin befindlichen bearbeitet wurden:

```rust
pub fn execute_task(task: KernelTask) -> Option<KernelTask> { ... }
```

Dieses Verhalten ermöglicht es, lang laufende Tasks auf dieselbe Weise darzustellen wie kurze Tasks.
Insbesondere das Senden über die serielle Schnittstelle profitiert hiervon, da der sendende Thread solange blockiert werden kann, bis alle Daten übertragen wurden und Nutzer-Code den Fall einer teilweisen Übertragung nicht gesondert behandeln muss.
Das [Kapitel zur seriellen Schnittstelle](uart.md) behandelt dieses Thema in genauerem Detail.

## Downgrade-Task im Detail

Der Downgrade-Task ist ein kritischer Bestandteil des Kernels, weshalb hier weiter darauf eingegangen wird.
Wie im [Kapitel zum Kernel-Design](kernel.md) beschrieben, kann der Thread-Modus der Cortex-M4 CPU auf dem Main- oder dem Process-Stack ausgeführt werden und kann auf unprivilegierten Code beschränkt werden.
Dieses Optionen werden über das CONTROL-Register gesteuert:

![Erklärung der Bits im CONTROL Register](assets/control_register.png)

Das [`cortex_m`](https://docs.rs/cortex-m/latest/cortex_m/)-Crate beinhaltet die Bit-Definition für das *nPRIV*-Bit:

```rust
/// Downgrade Thread-Mode to unprivileged mode.
let mut control = cortex_m::register::control::read();
control.set_npriv(Npriv::Unprivileged);
unsafe { cortex_m::register::control::write(control); }
```

Dieser Code wechselt jedoch nicht den aktiven Stack-Pointer, da dies im [Dispatcher](dispatcher.md) geschieht beim Wechsel zurück in den unterbrochenen Thread.

## Fußnoten

[^security] Der Begriff [*Sicherheit*](https://www.sichere-industrie.de/safety-security-unterschied-erklaert-kombination-ziele-industrial-security/) hat im Englischen zwei Bedeutungen: 
*Security* beschreibt den Schutz vor nicht autorisierten Zugriffen.
*Safety* beschreibt den Schutz vor destruktiven Effekten wie Beschädigungen oder Verletzungen.  
