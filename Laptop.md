# Hardware

NOTE: Dropped this into its own page so I don't lose information, even though I'm focusing on a desktop variant right now.

A very shitty laptop.

My current plan is to just cut power when the lid is closed, but I may decide to make it a bit more advanced than that. Either way, it'll automatically turn on when open and turn off when closed.

## Components

| Component             | Model information                | Where to buy               | Documentation            |
|-----------------------|----------------------------------|----------------------------|--------------------------|
| Microcontroller       | STM32F103RET6                    | [Ali Express][mc-buy]      | [PDF][mc-docs]           |
| (L) Display           | HJ070NA-13A (7" tablet display)  | [Ali Express][display-buy] | [PDF][display-docs]      |
| (L) LVDS Transmitter  | DS90C385A                        | [Digikey][lvds-trans-buy]  | [PDF][lvds-trans-docs]   |

Still needed:

* SD card-related components.
* PS/2 Keyboard.
* Case.

<small>Table items prefixed with `(L)` are for the laptop variant only. I need to figure out how to organize this better.</small>

## Development Tools and Services

| Tool/Service          | Model information                | Where to buy                 | Documentation            |
|-----------------------|----------------------------------|------------------------------|--------------------------|
| Programmer            | ST-Link V2                       | [Ali Express][programmer-buy]| TODO                     |

PCBs from [Fusion PCB](https://www.seeedstudio.com/fusion_pcb.html). 10cm×10cm boards are $5 for 10 boards.

[programmer-buy]: https://www.aliexpress.com/item/FREE-SHIPPING-ST-Link-V2-stlink-mini-STM8STM32-STLINK-simulator-download-programming-With-Cover/1810358353.html

## Design

...








<!-- component-related links -->

[mc-buy]: https://www.aliexpress.com/item/STM32F103RET6-ARM-STM32-Minimum-System-Development-Board-Module-For-arduino-Minimum-System-Board-STM32F103C8T6-upgrade-version/32783212996.html
[mc-docs]: http://www.st.com/content/ccc/resource/technical/document/datasheet/59/f6/fa/84/20/4e/4c/59/CD00191185.pdf/files/CD00191185.pdf/jcr:content/translations/en.CD00191185.pdf

[display-buy]: https://www.aliexpress.com/item/original-7-inch-tablet-pc-HJ070NA-13A-M1-A1-for-A500-A100-1024-600-LVDS-lcd/32829514109.html
[display-docs]: http://www.haoyuelectronics.com/service/A10-A20/DateSheet/LCD/HJ070NA-13A_Pre-SPEC(V02).pdf

[lvds-trans-buy]: https://www.digikey.com/product-detail/en/texas-instruments/DS90C385AMTX-NOPB/DS90C385AMTX-NOPBCT-ND/3440158
[lvds-trans-docs]: http://www.ti.com/lit/ds/symlink/ds90c385a.pdf

[dev-board-buy]: https://www.digikey.com/product-detail/en/stmicroelectronics/NUCLEO-F429ZI/497-16280-ND/5806777
[dev-board-docs]: http://www.st.com/en/evaluation-tools/nucleo-f429zi.html