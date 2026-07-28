<h1 align="center">Hi, I'm León 👋</h1>
<h3 align="center">Biomedical Engineering student (Colombia 🇨🇴) — from sensor to insight</h3>
<p align="center">I build the embedded hardware that captures physiological signals, and the software that turns them into decisions</p>
<p align="center"><em>Estudiante de Ingeniería Biomédica: construyo el hardware que captura señales fisiológicas y el software que las convierte en decisiones</em></p>

<br>

### 🔭 Currently / Actualmente
- 🌱 Still a student, learning by building — biosignals, embedded systems & applied ML *(todavía estudiante, aprendiendo construyendo — bioseñales, sistemas embebidos y ML aplicado)*
- 🤖 Exploring AI-assisted development to build faster while I learn the fundamentals *(explorando desarrollo asistido por IA para construir más rápido mientras aprendo las bases)*
- 🌎 Open to remote internships / junior roles in health-tech, embedded systems or applied data *(abierto a prácticas o roles junior remotos en health-tech, sistemas embebidos o datos aplicados)*

<br>

### 🧰 Tech stack

**Languages** &nbsp;`Python` · `MicroPython` · `SQL` · `HTML/CSS`

**Embedded & hardware** &nbsp;`ESP32` · `I²C` · `SPI` · `UART` · `BLE` · `IR (NEC)` · `ADC / DAC / PWM` · analog signal conditioning

**Data & analysis** &nbsp;`pandas` · `NumPy` · `Matplotlib` · `Jupyter` · statistical modeling

**Web & automation** &nbsp;`Django` · `n8n` · REST/webhooks · `Git & GitHub`

<br>

### 🔬 Biomedical Instrumentation

> **[SmartHand Rehab](https://github.com/arboledaLeon/smarthand-rehab-guante-instrumentado-esp32)** — Instrumented glove for hand rehabilitation monitoring
>
> Wearable glove with flex sensors that measures finger flexion angle, **Range of Motion (ROM)** and repetitions during therapy sessions. Includes an analog conditioning stage (op-amp + adjustable offset per channel), on-device OLED feedback for the patient, a desktop app with per-finger charts, and automatic session logging to the cloud with remote query via Telegram.
>
> *Guante instrumentado que mide ángulo de flexión, ROM y repeticiones. Incluye acondicionamiento analógico, retroalimentación en pantalla para el paciente, app de escritorio y registro automático de sesiones en la nube.*
>
> `ESP32` · `MicroPython` · `Python/tkinter` · `n8n` · analog conditioning · clinical metrics

<br>

### 🔌 Embedded Systems

Coursework projects in digital electronics — each one documented with the real problems I ran into and how I solved them.
*Proyectos de electrónica digital, cada uno documentado con los problemas reales que encontré y cómo los resolví.*

| Project | What it does | Key concepts |
|---|---|---|
| **[Semáforo + Vúmetro + Melodía](https://github.com/arboledaLeon/esp32-semaforo-vumetro-melodia-tactil)** | Traffic light that starts on a clap, doubles as an audio VU meter and plays a melody on touch | Direct GPIO register writes (`mem32`), DAC sine synthesis, capacitive touch |
| **[Matriz LED + Clima + Servo](https://github.com/arboledaLeon/esp32-matriz-led-clima-servo-control-remoto)** | IR-remote controlled 32×8 LED matrix with servo, temperature logging and NTP clock | IR decoding (NEC), SPI daisy-chain, current budgeting / brown-out |
| **[OLED multimodo + Pixmob](https://github.com/arboledaLeon/esp32-oled-control-remoto-vumetro-pixmob)** | 6-mode OLED panel (clock, scroll, icons, images, VU meter) plus IR control of a Pixmob wristband | Non-blocking design with `ticks_ms`, partial display refresh, IR TX/RX conflict |
| **[Audio Bluetooth + Osciloscopio](https://github.com/arboledaLeon/esp32-audio-bluetooth-osciloscopio)** | Streams audio over BLE to a PC app while drawing the waveform live on the OLED | BLE UART streaming, buffer flow control, Windows threading (STA/MTA) |

<br>

### 📌 Data & Applications

- 🏥 **[Registro Post-Quirúrgico](https://github.com/Alejandro-Valen/Registro_Post_Quirurgico)** *(collaborative with @Alejandro-Valen)* — Remote post-surgical patient monitoring system (Django + WhatsApp bot + clinical rule engine). My role: clinical/product architecture and directing development. *Sistema de seguimiento remoto de pacientes post-quirúrgicos.*
- ⚽ **[mundial-predictor](https://github.com/arboledaLeon/mundial-predictor)** — Statistical football value-bet detection system (Dixon-Coles + ELO models). *Sistema de análisis estadístico para detectar value bets.*
- 🌿 **[cannabis-eda-project](https://github.com/arboledaLeon/cannabis-eda-project)** — Exploratory data analysis of 8,910 cannabis strains: data quality, chemical-medicinal profiling and pricing. *EDA de calidad de datos y perfil químico-medicinal.*

<br>

### 📫 Contact
📧 arboledaleon46@gmail.com
