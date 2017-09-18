# Hardware

The overall design will be in a typical laptop-ish style &mdash; a bottom half with keyboard and system internals, and a display that folds down on top of it.

My current plan is to just cut power when the lid is closed, but I may decide to make it a bit more advanced than that. Either way, it'll automatically turn on when open and turn off when closed.

## Components

| Component             | Model information                | Where to buy               | Documentation            |
|-----------------------|----------------------------------|----------------------------|--------------------------|
| Microcontroller       | STM32F103CBT6                    | [Ali Express][mc-buy]      | [PDF][mc-docs]           |
| Display               | HJ070NA-13A (7" tablet display)  | [Ali Express][display-buy] | [PDF][display-docs]      |
| LVDS Transmitter      | DS90C385A                        | [Digikey][lvds-trans-buy]  | [PDF][lvds-trans-docs]   |
| STM32 Dev Board       | NUCLEO-F429ZI                    | [Digikey][dev-board-buy]   | [st.com][dev-board-docs] |

[mc-buy]: https://www.aliexpress.com/item/STM32-ARM-STM32F103C8T6-Minimum-System-Development-Board-Module/32480027148.html
[mc-docs]: https://media.digikey.com/pdf/Data%20Sheets/ST%20Microelectronics%20PDFS/STM32F103x8,B.pdf

[display-buy]: https://www.aliexpress.com/item/original-7-inch-tablet-pc-HJ070NA-13A-M1-A1-for-A500-A100-1024-600-LVDS-lcd/32829514109.html
[display-docs]: http://www.haoyuelectronics.com/service/A10-A20/DateSheet/LCD/HJ070NA-13A_Pre-SPEC(V02).pdf

[lvds-trans-buy]: https://www.digikey.com/product-detail/en/texas-instruments/DS90C385AMTX-NOPB/DS90C385AMTX-NOPBCT-ND/3440158
[lvds-trans-docs]: http://www.ti.com/lit/ds/symlink/ds90c385a.pdf

[dev-board-buy]: https://www.digikey.com/product-detail/en/stmicroelectronics/NUCLEO-F429ZI/497-16280-ND/5806777
[dev-board-docs]: http://www.st.com/en/evaluation-tools/nucleo-f429zi.html