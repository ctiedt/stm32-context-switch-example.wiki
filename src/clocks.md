# Clocks & Systemtimer

Dieses Kapitel beschreibt die Auswahl des Systemtakts auf dem STM32F446RE, die Funktionsweise des System-Timers und gibt einen ersten Einblick in den Boot-Prozess des Kernels.

## Systemtakt

Der STM32F446RE verfügt über mehrere Quellen um den Systemtakt zu generieren und der CPU und Peripherie zur Verfügung zu stellen.
Nach dem Reset wird der interne *High Speed Internal (HSI)* Takt mit einer Taktrate von 16 MHz als Systemtakt (*SYSCLK*) genutzt.
Der Systemtakt wird durch den *AHB Prescaler* geteilt und so zum CPU-Takt (*HCLK*).
Die Bibliothek `stm32f4xx_hal` abstrahiert diesen Prozess weitestgehend und reduziert die Auswahl von SYSCLK und HCLK auf wenige Zeilen Code:

```rust
use cortex_m_rt::entry;
use stm32f4xx_hal::pac::{self};

#[entry]
fn main() -> ! {
    // Treat peripherals as data and mark it as in-use.
    let dp = pac::Peripherals::take().unwrap();

    // Turn raw peripheral into nice wrapper type.
    let rcc = dp.RCC.constrain();
    let clocks = rcc.cfgr
        // Use ST-LINK's 8 MHz clock signal.
        .use_hse(8.mhz())
        .bypass_hse_oscillator()
        // Set CPU clock to 8 MHz.
        .hclk(8.MHz())
        // Commit and switch clock configuration.
        .freeze();

    todo!("rest of kernel")
}
```

## System-Timer

Der Cortex-M4 Prozessor verfügt über einen *System-Timer (SysTick, STK)*, welcher vom Kernel genutzt wird um den nächsten Kontextwechsel anzustoßen.
Intern verfügt der System-Timer über einen Zähler und einen *reload value*.
Der Zähler wird mit jedem Takt um 1 dekrementiert und beim erreichen von 0 mit dem reload value neu geladen.
Optional kann dabei auch die SysTick Exception ausgelöst werden.
Der System-Timer kann als Takt den CPU-Takt oder eine durch 8 geteilte Version nutzen.
Auch hier erleichter die HAL-Bibliothek die Konfiguration:

```rust
    // After clock initialization.

    // SysTick Timer is a "core peripheral", a part of the CPU.
    let cp = pac::CorePeripherals::take().unwrap();

    // Enable SysTick exception and start with 1 ms timeout.
    let mut systick = cp.syst.counter_hz(&clocks);
    systick.listen(SysEvent::Update);
    systick.start(1000.Hz()).unwrap();
```

Die SysTick-Exception benötigt einen Handler:
```rust
#[exception]
fn SysTick() {
    todo!("Trigger context switch")
}
```

Damit ist die Konfiguration des Systemtakts und des System-Timers abgeschlossen und im Abstand von einer Millisekunde wird die Exception ausgelöst.

**Wichtig:**
Wie im [vorherigen Kapitel](kernel.md) beschrieben, kann der Thread-Modus auf dem Cortex-M4 Prozessor im unprivilegierten Modus laufen.
In diesem Modus darf die Konfiguration des System-Timers nicht verändert werden.
Im nächsten [Kapitel zum Boot-Prozess und Thread-Modell](threads.md) wird hierauf weiter eingegangen.

## Auswirkungen des System-Timers auf die Performance

Die Wahl des Intervalls, in welchem der System-Timer auslösen soll kann die Performance des gesamten Systems beeinflussen.
Ein zu kurzes Intervall lässt nicht genug Zeit um tatsächlich wertvolle Arbeit zu verrichten und ein zu langes Intervall wirkt sich negativ auf die Latenz aus.
Im [Kapitel zur Nutzung des UARTs](uart.md) wird darauf weiter eingegangen.
