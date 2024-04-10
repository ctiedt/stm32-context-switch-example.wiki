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
    let svc_address = return_address.sub(1) as *const u8;
    /// Call number is first byte of this instruction.
    /// https://developer.arm.com/documentation/ddi0419/c/Application-Level-Architecture/The-Thumb-Instruction-Set-Encoding/16-bit-Thumb-instruction-encoding/Conditional-branch--and-Supervisor-Call?lang=en
    let number = *svc_address.add(0);
    SyscallNumber::from(number)
}
```

TODO: Beschreiben, wie der SP an diese Funktion übergeben wird.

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


## Fußnoten

[^sync]: Im Gegensatz zu den meisten anderen Exceptions wird SVCall *synchron* behandelt. 
Das bedeutet, dass sie sofort, unverzüglich nach der Ausführung der `svc`-Instruktion behandelt wird.
Diese Eigenschaft erleichtert die Parameterübergabe und die Rückgabe von Werten.
