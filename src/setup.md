# Hardware & Toolchain

Um einen möglichst schnellen Einstieg in das Projekt zu ermöglichen werden in diesem Kapitel die verwendete Hardware, Software und ein minimaler Setup mithilfe von [CLion](https://www.jetbrains.com/clion/) beschrieben.

- STM32 Board & Toolchain
- Debugger in CLion einrichten
- Nützliche Tools (TeraTerm, GDB console, stlink)Mit Verweis auf embedded Rust book


## Verwendete Hardware

Dieses Projekt wurde auf einem [STM32 Nucleo-64](https://www.st.com/en/evaluation-tools/nucleo-f446re.html) Evaluierungs-Board von STMicroelectronics entwickelt.
Verbaut ist ein [STM32F446RE](https://www.st.com/en/microcontrollers-microprocessors/stm32f446re.html) Mikrocontroller mit 512 KiB Flash-Programmspeicher, 128 KiB RAM und einer [ARM Cortex-M4](https://developer.arm.com/Processors/Cortex-M4) CPU, welche mit einer Taktrate von max. 180 MHz läuft.
Neben dem Mikrocontroller sind noch eine LED (Pin PA5), ein Knopf (Pin PC13), ein Reset-Knopf und ein ST-Link mit serieller Schnittstelle über USB verbaut.
Der ST-Link stellt außerdem einen 8 MHz Takt bereit.

![An image of the development board](https://www.st.com/bin/ecommerce/api/image.PF262063.en.feature-description-include-personalized-no-cpn-large.jpg)


## Rust Toolchain und CLion

Das Projekt ist in der Programmiersprache [Rust](TODO: Rust) geschrieben.
Um die Codebeispiele zu verstehen wird dringendst empfohlen, sich damit vertraut zu machen und die benötigte Toolchain zu installieren.
Nach der Installation von [`rustup`](TODO: Rustup) muss die passende Toolchain[^toolchain] für den verwendeten Prozessor installiert werden:
```bash
rustup target add thumbv7em-none-eabi
```

Um mithilfe von CLion[^clion-deprecation] zu debuggen, werden die "Embedded Development Support"-Erweiterung und [openOCD](https://openocd.org/) benötigt.
In CLion kann eine neue Konfiguration hinzugefügt werden, um mit einem Klick das Projekt zu kompilieren, auf den Mikrocontroller zu laden und den Debugger zu aktivieren:  
![CLion Debugger Setup](assets/clion_debugger_config.png)

Dazu muss ein neues Target erstell werden:  
![CLion Target Setup](assets/clion_target_config.png)

Nun sollte ein die IDE bereit sein:  
![CLion Run Button](assets/run_button.png)

Um später über die serielle Schnittstelle zu kommunizieren, kann ein Programm wie [Tera Term](https://github.com/TeraTermProject/teraterm) oder [PuTTY](https://www.putty.org/) genutzt werden.
Die Software [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html) kann dabei helfen, sich mit den Fähigkeiten des verbauten Mikrocontrollers vertraut zu machen.
Zum Download wird ein Account bei STMicroelectronics benötigt.


## Projekt-Struktur und genutzte Bibliotheken

Den Einstiegspunkt für das Projekt bietet die Funktion `main` im Modul `main`.
Hier wird die Hardware konfiguriert und der Kernel gestartet.
Das `syscalls`-Modul enthält Stubs für den User-Space und den Kernel-Code um Systemaufrufe zu realisieren.
Die Module `task` und `scheduler` enthalten die Strukturen um neue Prozesse anzulegen und den Kernel zu starten.
Peripherie und Ausgabe werden in `bios` und `global_peripherals` behandelt.
Der Dispatcher und kritische Fehlerbehandlung werden in `dispatcher` behandelt.
In `fifo` befindet sich ein Pufferspeicher für die Ausgabe.

Um die CPU zu konfigurieren werden die [`cortex_m`](https://crates.io/crates/cortex-m) und [`cortex_m_rt`](https://crates.io/crates/cortex-m-rt) Crates genutzt, die Peripherie wird mit [`stm32f4xx_hal`](https://crates.io/crates/stm32f4xx-hal) konfiguriert.


## Eingbettete Programmierung

Bei der Softwareentwicklung für eingebette Systeme, insbesondere für Mikrocontroller, müssen einige Richtlinien beachtet werden.
Da dem Zielsystem meistens nur wenig Speicher zur Verfügung steht und keine virtuelle Speicherverwaltung[^virtmem] möglich ist, muss besonders beim allozieren von Speicher darauf geachtet werden, Fragmentation gering zu halten.
Dieses Projekt nutzt für die meisten Datenstrukturen keinen Heap-Speicher sondern Speicherbereiche fester Größe.
Auch wird ein Großteil der Rust-Standardbibliothek nicht unterstüzt.
Um Rust-typische Fehlermeldungen dennoch nutzen zu können, implementiert dieses Projekt einen [Panic-Handler](https://doc.rust-lang.org/nomicon/panic-handler.html), welcher versucht den Kontext über die serielle Schnittstelle zu übertragen. 

Das [Embedded Rust Book](https://docs.rust-embedded.org/book/) bietet weitere Einblicke in die Nutzung von Rust in eingebetteten Systemen.



[^toolchain]: Die ARM Cortex-M4 CPU nutzt den [ARMv7E-M Thumb](https://developer.arm.com/documentation/ddi0439/b/CHDDIGAC) Instruktionssatz. 
Der Rust-Compiler unterstützt diese Architektur als [Tier 2 without Host Tools](https://doc.rust-lang.org/nightly/rustc/platform-support.html#tier-2-without-host-tools). 
Sie [unterscheidet](https://www.st.com/content/st_com/en/arm-32-bit-microcontrollers/arm-cortex-m4.html) sich von der ARMv7-M Architektur durch eine optinale floating point unit und Vektorinstruktionen.

[^clion-deprecation]: Seit kurzem wird das Rust-Plugin für CLion nicht mehr unterstüzt. 
Möglicherweise funktioniert dieser Setup in Zukunft nicht mehr oder muss auf eine andere IDE angepasst werden.

[^virtmem]: Der Cortex-M4 besitzt eine sogenannte Memory Protection Unit, welche einzelne Speicherbereiche vor unprivilegierten Zugriffen schützen kann. 
Eine Unterscheidung zwischen logischen und physischen Adressen wird jedoch nicht unterstützt.
