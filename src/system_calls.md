# Systemaufrufe

Dieses Kapitel befasst sich mit dem Wechsel in den Kernel-Modus aus dem User-Modus heraus um privilegierte Operationen durchzuführen.
Der hierfür genutzte Mechanismus ist der sogenannte Systemaufruf, realisiert mithilfe der SVCall-Exception.

## Wie unterscheidet sich ein Systemaufruf von einem Funktionsaufruf?

Aus der Perspektive des Nutzers sieht ein Systemaufruf wie ein gewöhnlicher Funktionsaufruf aus, Argumente werden übergeben und ein Rückgabewert erhalten.
Im Gegensatz zu einem Funktionsaufruf läuft der aufgerufene Code jedoch im Kernel-Modus und nicht im User-Modus.
Um den Sicherheitsanforderungen zu genügen kann der Kernel nur über einen spezifischen Weg betreten werden, welcher Teil des Kernels selbst ist und so überprüfen kann, ob der aufrufende Thread die notwendige Berechtigung besitzt, die Operation auszuführen.
Dieser Weg ist die SVCall-Exception.

## Eintritt in den Kernel

Als Exception läuft SVCall im Kernel-Modus und hat einen festen Eintrittspunkt.
Der Code, der während eines Systemaufrufs ausgeführt wird ist somit kein Nutzer-Code sondern Teil des Kernels.
Die gewünschte Operation wird als Zahl codiert und bei der Behandlung der Exception werden die übergebenen Parameter auf Korrektheit überprüft bevor der tatsächliche Aufruf ausgeführt wird.
Der Prozessor verfügt über eine spezielle Instruktion - `svc` - um die SVCall-Exception sofort[^sync] auszulösen und zu behandeln.
In der Instruktion codiert ist die Nummer des Systemaufrufs.
Diese identifiziert die gewollte Operation, welche durch den Kernel ausgeführt werden soll.
Bei der Behandlung von SVCall werden Nummer und Arguments ausgelesen und der Aufruf als normaler Funktionsaufruf - diesmal im Kernel-Modus - ausgeführt.

## Auslesen der Aufrufnummer

Die Nummer des gewünschten Systemaufrufs wird in der ´svc´-Instruktion als *immediate value* codiert.
Die Adresse der Instruktion kann aus der Rücksprungadresse im Exception-Frame rekonstruiert werden.
Dazu wird der Pointer auf den ersten Wert des Exception-Frames benötigt und anschließend die Rücksprungadresse gelesen, anhand dessen die Adresse der `svc`-Instruktion berechnet und zuletzt die Nummer ausgelesen:

```rust
/// Extract syscall number from return address on stack.
unsafe fn get_syscall_number(stack_pointer: *const u32) -> Option<SyscallNumber> {
    /// Return address lies at 7th (index 6) position on the stack. Read it.
    /// It is a pointer to a 16 bit thumb instruction.
    let return_address = *stack_pointer.add(6) as *const u16;
    /// SVC instruction lies just before that. Compute its address.
    /// Cast it to *const u8 because we need to access its immediate byte.
    /// Offset it by one to access word just before return address.
    /// Immediate value is stored in the low byte.
    let svc_address = return_address.sub(1) as *const u8;
    /// Call number is first byte of this instruction.
    /// https://developer.arm.com/documentation/ddi0419/c/Application-Level-Architecture/The-Thumb-Instruction-Set-Encoding/16-bit-Thumb-instruction-encoding/Conditional-branch--and-Supervisor-Call?lang=en
    let number = *svc_address.add(0);
    SyscallNumber::from(number)
}
```

## Auslesen der Argumente

Für die Argumente werden die Register R0-R2 genutzt, welche ebenfalls im Exception-Frame liegen.
So können sie als Slice von 32-Bit Worten behandelt werden und bedürfen keiner besonderen Behandlung.
Auf diese Weise können maximal vier Argumente unterstützt werden, bisher werden jedoch nur drei benötigt:

```rust
/// Extract syscall arguments from pointer to exception frame.
unsafe fn get_syscall_arguments(stack_pointer: *mut u32) -> &'static mut [u32] {
    core::slice::from_raw_parts_mut(stack_pointer, 3)
}
```

Beide Funktionen werden genutzt um Nummer und Argumente vorzubereiten und den entsprechenden Aufruf auszuführen:

```rust
/// Decodes number and arguments for syscall from stack and calls corresponding handler.
pub unsafe extern fn handle_syscall(stack_pointer: *mut u32) {
    let number = get_syscall_number(stack_pointer).expect("invalid syscall number");
    let args = get_syscall_arguments(stack_pointer);

    match number {
        SyscallNumber::Write => handle_syscall_write(args),
        SyscallNumber::Increment => handle_syscall_increment(args),
        SyscallNumber::Block => handle_syscall_block(args),
        SyscallNumber::Spawn => handle_syscall_spawn(args),
    }
}
```

Wie im [Dispatcher](dispatcher.md#aufruf-des-kernel-task-handlers) muss bei der Behandlung eines Systemaufrufs das Layout des Stacks beachtet werden.
Dafür wird der SVCall-Handler in Assembly geschrieben und wählt den korrekten Stack-Pointer aus um den Exception-Frame zu finden:

```rust
#[naked]
#[no_mangle]
#[allow(non_snake_case)]
pub unsafe fn SVCall() {
    core::arch::asm!(
    // Determine which stack pointer to use (PSP or MSP) by looking at bit 2 in LR.
    // EXC_RETURN value looks like 31:5=1, 4=0 if FP, 3=0 if Handler, 2=0 if MSP.
    // Following code taken from: https://developer.arm.com/documentation/ka004005/latest/
    // We cannot simply `msr r0, SP`, because it is banked using the SPSEL bit in CONTROL and we are
    // always running in handler mode on MSP here.
    // Test bit 2 of LR and start conditional execution.
    "tst lr, #4",
    // If-then-else on Z flag.
    "ite eq",
    // Load corresponding stack pointer into R0.
    "mrseq r0, MSP",
    "mrsne r0, PSP",
    // Instruction Synchronization Barrier, necessary according to ARM.
    "isb",
    // R0 now contains relevant stack pointer.

    // Following code was reverse-engineered using godbolt.org.
    // TODO: Read up on calling-convention of thumbv7em-none-eabi.
    "push    {{r7, lr}}",
    "mov     r7, sp",
    "sub     sp, #8",
    // Call handle_syscall which does argument decoding etc.
    "bl      {handle_syscall}",
    "add     sp, #8",
    "pop     {{r7, pc}}",
    handle_syscall = sym handle_syscall,
    options(noreturn)
    )
}
```

## Rückgabewerte

Die Rückgabewerte eines Systemaufrufs werden über R0 und R1 zurück an den aufrufenden Thread gegeben.
Dabei enthält R0 einen Wert, welcher beschreibt ob der Aufruf erfolgreich war und R1 mögliche Ergebnisse.
Diese Darstellung wurde gewählt um genaue Kontrolle über das Layout[^layout] der Rückgabewerte zu haben, ist jedoch nicht sehr flexibel im Bezug auf unterstütze Werte.
Um einfacher damit zu arbeiten konvertiert eine Funktion die zwei Werte zu einem für Rust üblichen `Result`:

```rust
/// Helper function to decode the return code and value from a system call.
fn decode_result(r0: u32, r1: u32) -> Result<u32, SyscallError> {
    match r0 {
        x if x == ReturnCode::Ok as u32 => Ok(r1),
        x if x == ReturnCode::NotImplemented as u32 => Err(SyscallError::NotImplemented),
        x if x == ReturnCode::IncrementPastTen as u32 => Err(SyscallError::IncrementPastTen),
        x if x == ReturnCode::Busy as u32 => Err(SyscallError::Busy),
        other => Err(SyscallError::Unknown(other)),
    }
}

/// A simple syscall that increments a number by one until it reaches ten.
unsafe fn handle_syscall_increment(args: &mut [u32]) {
    let value = args[0];
    if value < 10 {
        args[0] = ReturnCode::Ok as u32;
        args[1] = value + 1;
    } else {
        args[0] = ReturnCode::IncrementPastTen as u32;
    }
}
```

## Systemaufrufe auf Nutzerseite

Um die Ausführung eines Systemaufrufs für den Endnutzer möglichst intuitiv und simpel zu gestalten, bietet der Kernel [Stub-Funktionen](https://en.wikipedia.org/wiki/Method_stub), welche die passenden Argumente entgegennehmen und den tatsächlichen Systemaufruf ausführen.
Ein Beispiel für einen Systemaufruf, welcher Argumente annimmt und Werte zurückgibt, ist der *Increment*-Aufruf.
Dieser nimmt eine Zahl *x* entgegen und gibt *x + 1* zurück, solange *x* kleiner als 10 ist.
In diesem Fall gibt der Aufruf einen Fehler zurück.
Der entsprechende Stub sieht wie folgt aus:

```rust
/// Increment `value` by one and return it.
pub fn increment(value: u32) -> Result<u32, SyscallError> {
    syscall!(SyscallNumber::Increment, value, 0, 0)
}
```

Hier wird ein Macro genutzt, um die Argumente auf R0-R2 zu verteilen, den Aufruf auszuführen und anschließend das Ergebnis wieder als `Result` codiert zurückzugeben:

```rust
macro_rules! syscall {
    ($number:expr, $arg0:expr, $arg1:expr, $arg2:expr) => {
        unsafe {
            let mut code = 0u32;
            let mut value = 0u32;
            core::arch::asm!(
                // Move arguments to argument registers.
                "mov r0, {arg0}",
                "mov r1, {arg1}",
                "mov r2, {arg2}",
                // Execute system call.
                "svc {number}",
                // Move return code and optional value into variables.
                "mov {code}, r0",
                "mov {value}, r1",
                // Need to hard-code number for SVC.
                number = const $number as u32,
                // Tell Rust to move arguments into registers.
                arg0 = in(reg) $arg0,
                arg1 = in(reg) $arg1,
                arg2 = in(reg) $arg2,
                // Also result needs to be in registers.
                code = out(reg) code,
                value = out(reg) value,
                // Tell Rust that these registers are clobbered.
                out("r0") _,
                out("r1") _,
                out("r2") _,
            );
            decode_result(code, value)
        }
    };
}
```

Der Kernel implementiert insgesamt fünf Systemaufrufe:

| Name      | Beschreibung                                            |
| --------- | ------------------------------------------------------- |
| Increment | Erhöht eine Zahl um 1 solange diese kleiner als 10 ist. |
| Write     | Sendet Daten über die serielle Schnittstelle.           |
| Block     | Blockiert den aktuellen Thread, nützlich für Debugging. |
| Spawn     | Erzeugt einen neuen Thread.                             |
| ToggleLed | Ändert den Zustand der verbauten LED.                   |

## Fußnoten

[^sync]: Im Gegensatz zu den meisten anderen Exceptions wird SVCall *synchron* behandelt. 
Das bedeutet, dass sie sofort, unverzüglich nach der Ausführung der `svc`-Instruktion behandelt wird.
Diese Eigenschaft erleichtert die Parameterübergabe und die Rückgabe von Werten.

[^layout]: Theoretisch können Rust-Enums vorhersagbar im Speicher ausgelegt werden.
Dazu kann das [`repr`-Attribut auf Typen genutzt werden](https://github.com/rust-lang/rfcs/blob/master/text/2195-really-tagged-unions.md).
[Testprogramme](https://godbolt.org/z/MYKMvj8vf) hierzu zeigten jedoch, dass die Komponenten eines Enums nicht wie angenommen in Registern, sondern auf dem Stack abgelegt wurden.
