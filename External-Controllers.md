To get  your DS3 / DS4 working with Vita, you can use [MiniVitaTV](https://github.com/TheOfficialFloW/MiniVitaTV) or [ds34vita](https://github.com/MERLev/ds34vita) plugins, you can see the difference in the table below. <br>
Author recommends to go with [MiniVitaTV](https://github.com/TheOfficialFloW/MiniVitaTV)

|               | Vita + [MiniVitaTV](https://github.com/TheOfficialFloW/MiniVitaTV) | Vita + [ds34vita](https://github.com/MERLev/ds34vita) | PS TV |
| ------------- | ------------- | ------------- | ------------- |
| **Buttons remap** | **+** | **+** | **+** |
| **Touch remap** | [ds4Touch](https://github.com/MERLev/ds4Touch) | **+** | [ds4Touch](https://github.com/MERLev/ds4Touch)<br>Emulate touch pointers disabled in quick menu |
| **Gyro remap** | [DS34Motion](https://github.com/MERLev/DS34Motion) | [DS34Motion](https://github.com/MERLev/DS34Motion) | [DS34Motion](https://github.com/MERLev/DS34Motion) |
| **Vibration** | **+** | **-** | **+** |
| **Max controllers** | **4** | **2** | **4** |
| **Change port** | **+** | **-** | **+**
| [**Issues and limitations**](#issueslimitationsfixes) | - **PS4Link** not connecting. <br> - **Vita** buttons are not working in **Adrenaline** and **Retroarch**. <br> - Touch mappings in **Adrenaline** are not working. <br> - Vita analogs are not working. | - Pairing issues. <br> - **L2 R2 L3 R3** not working / emulating in **Adrenaline**. | |
| **Download** | [MiniVitaTV](https://github.com/MERLev/MiniVitaTV/releases) <br> [ds4Touch](https://github.com/MERLev/ds4Touch/releases) <br> [DS34Motion](https://github.com/MERLev/DS34Motion/releases) | [ds34vita](https://github.com/MERLev/ds34vita/releases) <br> [ds4Touch](https://github.com/MERLev/ds4Touch/releases) <br> [DS34Motion](https://github.com/MERLev/DS34Motion/releases) |  [ds4Touch](https://github.com/MERLev/ds4Touch/releases) <br> [DS34Motion](https://github.com/MERLev/DS34Motion/releases) |
| **tai/config.txt** <br> Order matters ! | _*KERNEL <br> ur0:tai/reVita.skprx <br> ur0:tai/minivitatv.skprx <br> ur0:tai/ds3.skprx <br> ur0:tai/ds4touch.skprx <br> ur0:tai/ds34motion.skprx <br> *ALL <br> ur0:tai/ds34motion.suprx <br> *MAIN <br> ur0:tai/reVitaMotion.suprx_ | _*KERNEL <br> ur0:tai/reVita.skprx <br> ur0:tai/ds34vita.skprx <br> ur0:tai/ds34motion.skprx <br> *ALL <br> ur0:tai/ds34motion.suprx <br> *MAIN <br> ur0:tai/reVitaMotion.suprx_ | _*KERNEL <br> ur0:tai/reVita.skprx <br> ur0:tai/ds4touch.skprx <br> ur0:tai/ds34motion.skprx <br> *ALL <br> ur0:tai/ds34motion.suprx <br> *MAIN <br> ur0:tai/reVitaMotion.suprx_ |

## Issues/Limitations/Fixes

### MiniVitaTV

- **PS4Link** not connecting
  - No fix exists other then disabling **MiniVitaTV**
- **Adrenaline** and **Retroarch** - **Vita** buttons are not working 
  - Enable [Profile>Controller>Emulate DS4](Profile#controller)
- Touch mappings in **Adrenaline** are not working
  - Use **reVita** touch remaps instead 
- **Vita** analogs are not working 
  - Use [this MiniVitaTV version](https://github.com/MERLev/MiniVitaTV/releases) 

### ds34vita

- Pairing issues 
  - Unfortunately I was not able to reproduce/fix this. You can temporally switch to **ds4vita** / **MiniVitaTV** for pairing 
- **L2 R2 L3 R3** not working / emulating in **Adrenaline** 
  1. Use official adrenaline settings to set backtouch as your **L2 R2 L3 R3**. 
  2. Create reVita [remap rules](remap-rules) 
     - **'L2 > BackTouch TopLeft'**
     - **'R2 > BackTouch TopRight'**
     - **'L3 > BackTouch BottomLeft'**
     - **'R3 > BackTouch BottomRight'**
