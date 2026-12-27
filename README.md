# 1-Axis Solar Tracker (STM32L4)

## English

A single-axis solar tracker (up/down axis) based on an **STM32L4** microcontroller (e.g., Nucleo-L476RG / Nucleo-L432KC). The project uses 4 photoresistors (LDRs), proportional servo control, a **custom 3D-printed structure**, and deep sleep (**STOP Mode**) with **RTC** wake-up to minimize power consumption.

### Key Features

* **Custom 3D-Printed Enclosure:** The entire mechanical frame and mounts were independently designed and 3D printed.
* **Light Measurement:** Reads 4 LDR sensors via the 12-bit `ADC1` peripheral (channels `IN1`–`IN4`) and converts raw ADC values into `lux`.
* **Proportional Control:** The servo movement step (PWM on `TIM3_CH1`, 50 Hz) scales proportionally to the light difference between the top and bottom sensors.
* **Dedicated Servo Power:** The servo is powered separately via a battery holder and batteries to ensure stable voltage and prevent brownouts.
* **Power Saving:** After adjusting the panel position, the MCU enters `STOP Mode` and wakes up approximately every 15 seconds via the `RTC WakeUp Timer` interrupt.
* **UART Debugging:** Outputs live sensor data (Top, Bottom, Diff, servo position) and sleep/wake status over `USART2` (9600 bps).

### Bill of Materials (BOM)

* **Microcontroller:** STM32L4 series board (e.g., NUCLEO-L476RG / NUCLEO-L432KC)
* **Mechanical Structure:** Custom-designed 3D-printed frame and mounts
* **Servo:** [MG996R Digital Servo 55g 13kg/cm (metal gears)](https://allegro.pl/produkt/serwo-cyfrowe-mg996r-55g-13kg-cm-glowna-zebatka-metal-do-projektow-diy-5d99f453-f75a-4694-82f1-2612556e0063?offerId=19232291350)
* **Servo Power Supply:** Battery holder + batteries
* **Solar Panel:** [Solar Cell 3.5W / 6V (165x135x3mm)](https://botland.com.pl/panele-sloneczne-malej-mocy/6988-ogniwo-sloneczne-35w6v-165x135x3mm-5904422335328.html)
* **Power Management:** [Waveshare 16120 Solar Power Manager (6V–24V)](https://botland.com.pl/akcesoria-do-paneli-slonecznych/19543-modul-zarzadzania-energia-sloneczna-do-panelu-slonecznego-6v-24v-waveshare-16120-5904422371609.html)
* **Battery:** [Xtar 14500 Li-Ion 800mAh Protected Cell](https://botland.com.pl/akumulatory-li-ion/7202-ogniwo-14500-li-ion-xtar-800mah-z-zabezpieczeniami-6952918341338.html)
* **Wires:** [Velleman KMOW PVC Stranded Wire Set (10 colors, 60m)](https://botland.com.pl/przewody-pcv/13012-velleman-kmow-zestaw-przewodow-drucianych-pvc-linka-10-kolorow-60m-5410329217679.html)
* **Sensors:** 4x photoresistor (LDR) + resistors for voltage dividers

### Hardware & Peripheral Configuration

| Peripheral | Function | Configuration |
| :--- | :--- | :--- |
| **ADC1 (IN1–IN4)** | 4x LDR sensors | 12-bit, Single-ended, 640.5 Cycles |
| **TIM3 (CH1)** | Servo PWM signal | Prescaler: `3`, Period: `19999` (50 Hz @ 4 MHz) |
| **RTC** | Sleep wake-up | Internal WakeUp, LSE (32.768 kHz), EXTI line 20 |
| **USART2** | Serial Debug | Asynchronous, 9600 bps |
| **I2C1** | Initialized | Ready for future expansion |

### Important Settings (STM32CubeIDE)

1. **Clocks:** `MSI` set to `4 MHz` (Range 6) as `SYSCLK`, `LSE` set to `Crystal/Ceramic Resonator` with `MSI PLL Mode` enabled.
2. **Interrupts (NVIC):** Enable `RTC wake-up interrupt through EXTI line 20` (required to wake up from STOP mode).
3. **Float support in `sprintf`:**
   * *Properties → C/C++ Build → Settings → Tool Settings → MCU Settings*
   * Check: **Use float with printf from newlib-nano (`-u _printf_float`)**

### Authors
* **KarliosPL** - co-author
* **Karolkks** – co-author
* **jakubbnowakk80** – co-author

---

## Polski

Jednoosiowy tracker słoneczny (oś góra/dół) oparty na mikrokontrolerze **STM32L4** (np. Nucleo-L476RG / Nucleo-L432KC). Projekt wykorzystuje 4 fotorezystory (LDR), sterowanie proporcjonalne serwem, **samodzielnie zaprojektowaną konstrukcję z druku 3D** oraz tryb głębokiego uśpienia (**STOP Mode**) z wybudzaniem przez **RTC** w celu minimalizacji zużycia energii.

### Główne funkcje

* **Autorska konstrukcja 3D:** Cała konstrukcja nośna oraz mocowania zostały samodzielnie zaprojektowane i wydrukowane w technologii druku 3D.
* **Pomiar światła:** Odczyt z 4 fotorezystorów (LDR) za pomocą 12-bitowego przetwornika `ADC1` (kanały `IN1`–`IN4`) oraz przeliczanie wartości surowych na luksy (`lux`).
* **Sterowanie proporcjonalne:** Krok obrotu serwa (PWM na `TIM3_CH1`, 50 Hz) jest proporcjonalny do różnicy natężenia światła między górnymi a dolnymi czujnikami.
* **Osobne zasilanie serwa:** Serwo zasilane jest z dedykowanego koszyczka na baterie wraz z bateriami, co zapewnia stabilność pracy i chroni mikrokontroler przed spadkami napięcia.
* **Oszczędność energii:** Po wykonaniu korekty pozycji mikrokontroler wchodzi w tryb `STOP Mode` i jest wybudzany co ok. 15 sekund przez przerwanie `RTC WakeUp Timer`.
* **Debugowanie UART:** Wysyłanie bieżących odczytów (Top, Bottom, Diff, pozycja serwa) oraz statusów uśpienia przez `USART2` (9600 bps).

### Lista komponentów (BOM)

* **Mikrokontroler:** Płytka z serii STM32L4 (np. NUCLEO-L476RG / NUCLEO-L432KC)
* **Konstrukcja mechaniczna:** Samodzielnie zaprojektowana obudowa i uchwyty z druku 3D
* **Serwo:** [Serwo cyfrowe MG996R 55g 13kg/cm (zębatki metalowe)](https://allegro.pl/produkt/serwo-cyfrowe-mg996r-55g-13kg-cm-glowna-zebatka-metal-do-projektow-diy-5d99f453-f75a-4694-82f1-2612556e0063?offerId=19232291350)
* **Zasilanie serwa:** Koszyczek na baterie + baterie
* **Panel słoneczny:** [Ogniwo słoneczne 3,5W / 6V (165x135x3mm)](https://botland.com.pl/panele-sloneczne-malej-mocy/6988-ogniwo-sloneczne-35w6v-165x135x3mm-5904422335328.html)
* **Zarządzanie energią:** [Moduł zarządzania energią słoneczną 6V–24V Waveshare 16120](https://botland.com.pl/akcesoria-do-paneli-slonecznych/19543-modul-zarzadzania-energia-sloneczna-do-panelu-slonecznego-6v-24v-waveshare-16120-5904422371609.html)
* **Akumulator:** [Ogniwo 14500 Li-Ion Xtar 800mAh z zabezpieczeniami](https://botland.com.pl/akumulatory-li-ion/7202-ogniwo-14500-li-ion-xtar-800mah-z-zabezpieczeniami-6952918341338.html)
* **Przewody:** [Velleman KMOW zestaw przewodów PVC linka 10 kolorów 60m](https://botland.com.pl/przewody-pcv/13012-velleman-kmow-zestaw-przewodow-drucianych-pvc-linka-10-kolorow-60m-5410329217679.html)
* **Czujniki:** 4x fotorezystor (LDR) + rezystory do dzielników napięcia

### Sprzęt i konfiguracja peryferiów

| Peryferium | Funkcja | Konfiguracja |
| :--- | :--- | :--- |
| **ADC1 (IN1–IN4)** | 4x fotorezystor (LDR) | 12-bit, Single-ended, 640.5 Cycles |
| **TIM3 (CH1)** | Sygnał PWM dla serwa | Prescaler: `3`, Period: `19999` (50 Hz przy 4 MHz) |
| **RTC** | Wybudzanie ze snu | Internal WakeUp, LSE (32.768 kHz), EXTI line 20 |
| **USART2** | Terminal / Debug | Asynchronous, 9600 bps |
| **I2C1** | Zainicjalizowane | Gotowe do przyszłej rozbudowy |

### Ważne ustawienia (STM32CubeIDE)

1. **Zegary:** `MSI` na `4 MHz` (Range 6) jako `SYSCLK`, `LSE` jako `Crystal/Ceramic Resonator` z włączonym `MSI PLL Mode`.
2. **Przerwania (NVIC):** Włączone `RTC wake-up interrupt through EXTI line 20` (niezbędne do wybudzenia z trybu STOP).
3. **Obsługa float w `sprintf`:**
   * *Properties → C/C++ Build → Settings → Tool Settings → MCU Settings*
   * Zaznacz: **Use float with printf from newlib-nano (`-u _printf_float`)**

### Autorzy

* **KarliosPL** - współautor
* **Karolkks** – współautor
* **jakubbnowakk80** – współautor
