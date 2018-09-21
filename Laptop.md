# Hardware
       
A very shitty laptop.

My current plan is to just cut power when the lid is closed, but I may decide to make it a bit more advanced than that. Either way, it'll automatically turn on when open and turn off when closed.

## Components

| Component             | Model information           | Where to buy               | Documentation            |
|-----------------------|-----------------------------|----------------------------|--------------------------|
| Microcontroller       | STM32F103VCT6               | [Ali Express][mc-buy]      | [PDF][mc-docs], [st.com][mc-st-com] |
| Display               | AT070TN94 7" RGB LCD Screen | [Ali Express][display-buy] | [PDF][display-docs]      |
| Ribbon cable breakout board | 50-pin variant        | [Ali Express][ribbon-bo]   |                          |
| SD card breakout board|                             | [Ali Express][sd-bo]       |                          |
| Display PSU           | Texas Instruments TPS65150  | TODO, probably DigiKey     | [PDF][display-psu-docs]  |

Questions:

* Does the ribbon cable breakout board need some kind of headers? What headers will the custom PCB(s) need?

Still needed:

* PS/2 laptop-style keyboard + breakout board for the connector if it exists. (may be able to use a variant of the one used for the display? idk.)
* Case.

Notes:

* The microcontroller chosen has a SDIO interface, so no other ICs should be necessary for that.

## Development Tools and Services

| Tool/Service          | Model information                | Where to buy                 | Documentation            |
|-----------------------|----------------------------------|------------------------------|--------------------------|
| Programmer            | ST-Link V2                       | [Ali Express][programmer-buy]| TODO                     |

PCBs from [Fusion PCB](https://www.seeedstudio.com/fusion_pcb.html). 10cm×10cm boards are $5 for 10 boards.

[programmer-buy]: https://www.aliexpress.com/item/FREE-SHIPPING-ST-Link-V2-stlink-mini-STM8STM32-STLINK-simulator-download-programming-With-Cover/1810358353.html

## Design

...








<!-- component-related links -->

[mc-buy]: https://www.aliexpress.com/item/Cortex-M3-STM32F103VCT6-core-board-minimum-system-board-STM32-ARM-development-board/32609092448.html
[mc-docs]: http://www.st.com/content/ccc/resource/technical/document/datasheet/59/f6/fa/84/20/4e/4c/59/CD00191185.pdf/files/CD00191185.pdf/jcr:content/translations/en.CD00191185.pdf
[mc-st-com]: https://www.st.com/en/microcontrollers/stm32f103vc.html

[display-buy]: https://www.aliexpress.com/item/New-7-inch-AT070TN94-LCD-screen-165MM-100MM-50pin-RGB-interface-5mm-thickness/32812114630.html
[display-docs]: https://cdn-shop.adafruit.com/datasheets/AT070TN94.pdf

[ribbon-bo]: https://www.aliexpress.com/item/2-pcs-FPC-Connector-6-Position-8-10-12-20-24-30-40-50-60-Pin/32833887271.html

[display-psu-docs]: https://cds.linear.com/docs/en/datasheet/3524f.pdf

[sd-bo]: https://www.aliexpress.com/item/Free-shipping-Micro-SD-Shield-for-WeMos-D1-mini-TF-card-module/32709649671.html

[dev-board-buy]: https://www.digikey.com/product-detail/en/stmicroelectronics/NUCLEO-F429ZI/497-16280-ND/5806777
[dev-board-docs]: http://www.st.com/en/evaluation-tools/nucleo-f429zi.html