# Panduan: Membuat Project STM32 HAL dari Nol Tanpa STM32CubeIDE

> [!NOTE]
> Panduan ini menggunakan **STM32U5A9J-DK** (LED blink pada PE0) sebagai contoh konkret, tetapi prinsipnya berlaku untuk **semua MCU STM32**.

---

## Daftar Isi

1. [Prerequisites — Tools yang Harus Di-install](#step-0-prerequisites)
2. [Mendapatkan Firmware Package (CMSIS + HAL)](#step-1-firmware-package)
3. [Membuat Struktur Project](#step-2-project-structure)
4. [Mendapatkan Startup File dan Linker Script](#step-3-startup-linker)
5. [Membuat HAL Configuration Header](#step-4-hal-conf)
6. [Menulis Source Code](#step-5-source-code)
7. [Membuat Makefile](#step-6-makefile)
8. [Build, Flash, dan Debug](#step-7-build-flash)
9. [Tips dan Troubleshooting](#tips)

---

## Step 0: Prerequisites {#step-0-prerequisites}

### Tools yang harus di-install:

| Tool | Fungsi | Download |
|---|---|---|
| **ARM GCC Toolchain** | Cross-compiler untuk ARM Cortex-M | [developer.arm.com](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads) |
| **GNU Make** | Build system | Biasanya sudah ada di Git Bash, atau install via [chocolatey](https://chocolatey.org/): `choco install make` |
| **STM32CubeProgrammer** | Flash firmware ke board | [st.com](https://www.st.com/en/development-tools/stm32cubeprog.html) |
| **ST-LINK Driver** | USB driver untuk ST-LINK debugger | Biasanya terinstall bersama STM32CubeProgrammer |

### Verifikasi instalasi:

```bash
arm-none-eabi-gcc --version    # Harus muncul versi GCC
make --version                  # GNU Make
STM32_Programmer_CLI --version  # STM32CubeProgrammer CLI
```

> [!IMPORTANT]
> Pastikan `arm-none-eabi-gcc` dan `STM32_Programmer_CLI` ada di **PATH** sistem anda.

---

## Step 1: Mendapatkan Firmware Package (CMSIS + HAL Driver) {#step-1-firmware-package}

Ini adalah langkah **paling penting** — anda memerlukan 3 komponen dari ST:

### Apa yang diperlukan:

| Komponen | Isi | Ukuran |
|---|---|---|
| **CMSIS Core** | ARM Cortex-M core headers (`core_cm33.h`, `cmsis_gcc.h`, dll) | ~2 MB |
| **CMSIS Device** | Device-specific headers (`stm32u5a9xx.h` — definisi semua register) | ~2.5 MB |
| **HAL Driver** | Hardware Abstraction Layer (`stm32u5xx_hal_gpio.c`, dll) | ~5 MB |

### Cara mendapatkan:

#### Opsi A: Download dari GitHub (Direkomendasikan)

Setiap keluarga STM32 punya repository resmi di GitHub:

```bash
# Untuk STM32U5:
git clone https://github.com/STMicroelectronics/stm32u5xx_hal_driver.git
git clone https://github.com/STMicroelectronics/cmsis_device_u5.git

# Untuk STM32F4:
git clone https://github.com/STMicroelectronics/stm32f4xx_hal_driver.git
git clone https://github.com/STMicroelectronics/cmsis_device_f4.git

# CMSIS Core (sama untuk semua STM32):
git clone https://github.com/STMicroelectronics/cmsis_core.git
```

#### Opsi B: Download STM32Cube Firmware Package

Download full firmware package dari [st.com](https://www.st.com/en/embedded-software/stm32cube-mcu-mpu-packages.html):
- Untuk STM32U5: **STM32CubeU5** (~700 MB, berisi contoh, middleware, dll)
- Extract, lalu ambil folder `Drivers/` saja

#### Opsi C: Generate Dulu via STM32CubeMX, Lalu Copy

Jika hanya ingin file yang benar-benar dibutuhkan:
1. Buka **STM32CubeMX** (gratis, berdiri sendiri tanpa CubeIDE)
2. Pilih MCU/board anda
3. Generate project (pilih toolchain: Makefile)
4. Copy folder `Drivers/` ke project anda

> [!TIP]
> **Opsi C adalah yang paling mudah** karena CubeMX hanya menyalin HAL source files yang benar-benar dibutuhkan berdasarkan peripheral yang anda pilih.

---

## Step 2: Membuat Struktur Project {#step-2-project-structure}

Buat struktur folder berikut:

```
my-stm32-project/
├── Core/
│   ├── Inc/                    # Header files aplikasi anda
│   │   ├── main.h
│   │   ├── stm32u5xx_hal_conf.h
│   │   └── stm32u5xx_it.h
│   └── Src/                    # Source files aplikasi anda
│       ├── main.c
│       ├── stm32u5xx_it.c
│       ├── stm32u5xx_hal_msp.c
│       └── system_stm32u5xx.c
├── Drivers/
│   ├── CMSIS/
│   │   ├── Include/            # ARM core headers
│   │   └── Device/ST/STM32U5xx/
│   │       └── Include/        # Device register definitions
│   └── STM32U5xx_HAL_Driver/
│       ├── Inc/                # HAL headers
│       └── Src/                # HAL source files
├── startup/
│   └── startup_stm32u5a9njhxq.s   # Startup assembly
├── linker/
│   └── STM32U5A9NJHXQ_FLASH.ld    # Linker script
├── build/                      # Output (auto-generated)
└── Makefile
```

Di terminal:
```bash
mkdir -p Core/Inc Core/Src Drivers startup linker build
```

---

## Step 3: Mendapatkan Startup File dan Linker Script {#step-3-startup-linker}

### 3a. Startup File (.s)

File assembly yang di-execute pertama kali setelah MCU reset. Fungsinya:
- Set stack pointer
- Copy `.data` dari Flash ke RAM
- Zero-fill `.bss`
- Call `SystemInit()` lalu `main()`
- Definisi **vector table** (alamat semua interrupt handler)

**Dimana mendapatkannya:**

| Sumber | Lokasi file |
|---|---|
| GitHub `cmsis_device_u5` | `Source/Templates/gcc/startup_stm32u5a9xx.s` |
| STM32CubeU5 package | `Drivers/CMSIS/Device/ST/STM32U5xx/Source/Templates/gcc/startup_stm32u5a9xx.s` |
| CubeMX generated project | `Core/Startup/startup_stm32u5a9njhxq.s` |

> [!CAUTION]
> **Nama file startup bervariasi** tergantung varian MCU yang tepat. Pastikan sesuai dengan MCU anda:
> - `startup_stm32u5a9xx.s` (untuk semua STM32U5A9 generik)
> - `startup_stm32u5a9njhxq.s` (untuk varian TFBGA216 spesifik dari CubeMX)
> 
> Keduanya bisa dipakai, isinya hampir identik.

### 3b. Linker Script (.ld)

Mendefinisikan **memory layout** MCU — di mana Flash dan RAM berada, dan seberapa besar.

**Dimana mendapatkannya:**

| Sumber | Lokasi |
|---|---|
| GitHub `cmsis_device_u5` | `Source/Templates/gcc/linker/STM32U5A9xx_FLASH.ld` |
| CubeMX generated project | `STM32U5A9NJHXQ_FLASH.ld` (di root project) |

**Apa yang perlu anda periksa/sesuaikan di linker script:**

```ld
/* Pastikan ini sesuai dengan datasheet MCU anda */
MEMORY
{
  FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 4096K   /* STM32U5A9: 4MB Flash */
  RAM (xrw)   : ORIGIN = 0x20000000, LENGTH = 2496K   /* STM32U5A9: 2496KB SRAM */
  SRAM4 (xrw) : ORIGIN = 0x28000000, LENGTH = 16K     /* Low-power SRAM */
}
```

> [!WARNING]
> **Jangan asal tulis ukuran RAM!** Setiap varian STM32 punya ukuran RAM berbeda. Cek di datasheet atau Reference Manual MCU anda. Kesalahan di sini bisa menyebabkan crash yang sangat sulit di-debug.

---

## Step 4: Membuat HAL Configuration Header {#step-4-hal-conf}

File `stm32u5xx_hal_conf.h` mengontrol **modul HAL mana yang di-enable**. Untuk LED blink minimal, yang diperlukan hanya:

```c
/* Core/Inc/stm32u5xx_hal_conf.h */

#ifndef STM32U5xx_HAL_CONF_H
#define STM32U5xx_HAL_CONF_H

/* ========== Module Selection ========== */
#define HAL_MODULE_ENABLED
#define HAL_GPIO_MODULE_ENABLED      /* GPIO — untuk kontrol LED */
#define HAL_RCC_MODULE_ENABLED       /* RCC — clock configuration */
#define HAL_PWR_MODULE_ENABLED       /* PWR — power management */
#define HAL_CORTEX_MODULE_ENABLED    /* Cortex — SysTick, NVIC */
#define HAL_FLASH_MODULE_ENABLED     /* Flash — diperlukan oleh HAL internal */
#define HAL_EXTI_MODULE_ENABLED      /* EXTI — diperlukan oleh GPIO internal */
#define HAL_DMA_MODULE_ENABLED       /* DMA — diperlukan oleh beberapa HAL module */

/* ========== Oscillator Values ========== */
/* Sesuaikan dengan crystal/oscillator pada board anda */
#define HSE_VALUE    16000000UL    /* External oscillator: 16 MHz pada STM32U5A9J-DK */
#define HSI_VALUE    16000000UL    /* Internal HSI: 16 MHz */
#define MSI_VALUE    4000000UL     /* Internal MSI default: 4 MHz */
#define LSE_VALUE    32768UL       /* External LSE: 32.768 kHz */
#define LSI_VALUE    32000UL       /* Internal LSI: 32 kHz */
#define HSI48_VALUE  48000000UL    /* Internal HSI48: 48 MHz */

/* ========== System Configuration ========== */
#define VDD_VALUE          3300UL
#define TICK_INT_PRIORITY  15UL
#define USE_RTOS           0U
#define PREFETCH_ENABLE    1U

/* ========== Assert ========== */
#define assert_param(expr) ((void)0U)

/* ========== Include Headers ========== */
#ifdef HAL_RCC_MODULE_ENABLED
  #include "stm32u5xx_hal_rcc.h"
#endif
#ifdef HAL_GPIO_MODULE_ENABLED
  #include "stm32u5xx_hal_gpio.h"
#endif
#ifdef HAL_DMA_MODULE_ENABLED
  #include "stm32u5xx_hal_dma.h"
#endif
#ifdef HAL_CORTEX_MODULE_ENABLED
  #include "stm32u5xx_hal_cortex.h"
#endif
#ifdef HAL_FLASH_MODULE_ENABLED
  #include "stm32u5xx_hal_flash.h"
#endif
#ifdef HAL_PWR_MODULE_ENABLED
  #include "stm32u5xx_hal_pwr.h"
#endif
#ifdef HAL_EXTI_MODULE_ENABLED
  #include "stm32u5xx_hal_exti.h"
#endif

#endif /* STM32U5xx_HAL_CONF_H */
```

> [!TIP]
> Anda bisa mulai dengan file `stm32u5xx_hal_conf_template.h` yang ada di folder `Drivers/STM32U5xx_HAL_Driver/Inc/`, rename jadi `stm32u5xx_hal_conf.h`, lalu enable/disable modul sesuai kebutuhan.

---

## Step 5: Menulis Source Code {#step-5-source-code}

Anda perlu menulis **5 file** minimal:

### 5a. `Core/Inc/main.h` — Header Utama

```c
#ifndef __MAIN_H
#define __MAIN_H

#include "stm32u5xx_hal.h"        /* <-- Ini yang menghubungkan ke HAL */

void Error_Handler(void);

/* Pin definitions — sesuaikan dengan board anda */
#define LED_GREEN_Pin       GPIO_PIN_0
#define LED_GREEN_GPIO_Port GPIOE

#endif
```

> [!IMPORTANT]
> **Bagaimana tahu pin mana yang terhubung ke LED?**
> - Cek **schematic** board anda (biasanya ada di website ST)
> - Untuk STM32U5A9J-DK: LED GREEN = PE0, LED RED = PE1
> - Untuk Nucleo-F446RE: LED = PA5
> - Untuk STM32F4-Discovery: LED Green = PD12, Orange = PD13, Red = PD14, Blue = PD15

### 5b. `Core/Inc/stm32u5xx_it.h` — Interrupt Prototypes

```c
#ifndef __STM32U5xx_IT_H
#define __STM32U5xx_IT_H

void NMI_Handler(void);
void HardFault_Handler(void);
void MemManage_Handler(void);
void BusFault_Handler(void);
void UsageFault_Handler(void);
void SVC_Handler(void);
void DebugMon_Handler(void);
void PendSV_Handler(void);
void SysTick_Handler(void);

#endif
```

### 5c. `Core/Src/stm32u5xx_it.c` — Interrupt Handlers

```c
#include "main.h"
#include "stm32u5xx_it.h"

void NMI_Handler(void)       { while (1) {} }
void HardFault_Handler(void) { while (1) {} }
void MemManage_Handler(void) { while (1) {} }
void BusFault_Handler(void)  { while (1) {} }
void UsageFault_Handler(void){ while (1) {} }
void SVC_Handler(void)       { }
void DebugMon_Handler(void)  { }
void PendSV_Handler(void)    { }

/* CRITICAL: SysTick HARUS memanggil HAL_IncTick() */
void SysTick_Handler(void)
{
  HAL_IncTick();   /* Tanpa ini, HAL_Delay() akan hang selamanya */
}
```

### 5d. `Core/Src/stm32u5xx_hal_msp.c` — MSP (MCU Support Package) Init

```c
#include "main.h"

void HAL_MspInit(void)
{
  __HAL_RCC_PWR_CLK_ENABLE();
  
  /* Enable power supplies yang diperlukan board anda */
  /* STM32U5A9J-DK memerlukan VddIO2 untuk beberapa GPIO */
  HAL_PWREx_EnableVddIO2();
  HAL_PWREx_EnableVddA();
}
```

> [!NOTE]
> `HAL_MspInit()` dipanggil secara otomatis oleh `HAL_Init()`. Isinya **berbeda-beda** tergantung board. Untuk board Nucleo sederhana, mungkin cukup `__HAL_RCC_PWR_CLK_ENABLE()` saja.

### 5e. `Core/Src/main.c` — Program Utama

```c
#include "main.h"

void SystemClock_Config(void);
static void SystemPower_Config(void);
static void MX_GPIO_Init(void);

int main(void)
{
  HAL_Init();                /* 1. Init HAL (SysTick, Flash, Power) */
  SystemPower_Config();      /* 2. Configure power supply */
  SystemClock_Config();      /* 3. Configure system clock */
  MX_GPIO_Init();            /* 4. Init GPIO pins */

  while (1)                  /* 5. Main loop */
  {
    HAL_GPIO_TogglePin(LED_GREEN_GPIO_Port, LED_GREEN_Pin);
    HAL_Delay(500);
  }
}

void SystemClock_Config(void)
{
  /* Konfigurasi clock — SESUAIKAN DENGAN BOARD ANDA */
  /* Lihat Reference Manual bagian RCC */
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  HAL_PWREx_ControlVoltageScaling(PWR_REGULATOR_VOLTAGE_SCALE2);

  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_MSI;
  RCC_OscInitStruct.MSIState = RCC_MSI_ON;
  RCC_OscInitStruct.MSIClockRange = RCC_MSIRANGE_0;  /* 48 MHz */
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_NONE;
  HAL_RCC_OscConfig(&RCC_OscInitStruct);

  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_SYSCLK
                              | RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2
                              | RCC_CLOCKTYPE_PCLK3;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_MSI;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;
  RCC_ClkInitStruct.APB3CLKDivider = RCC_HCLK_DIV1;
  HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_1);
}

static void SystemPower_Config(void)
{
  /* Untuk STM32U5A9J-DK: switch ke SMPS regulator */
  HAL_PWREx_DisableUCPDDeadBattery();
  HAL_PWREx_ConfigSupply(PWR_SMPS_SUPPLY);
}

static void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};
  
  __HAL_RCC_GPIOE_CLK_ENABLE();   /* Enable clock untuk GPIO port E */

  HAL_GPIO_WritePin(LED_GREEN_GPIO_Port, LED_GREEN_Pin, GPIO_PIN_RESET);

  GPIO_InitStruct.Pin = LED_GREEN_Pin;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(LED_GREEN_GPIO_Port, &GPIO_InitStruct);
}

void Error_Handler(void)
{
  __disable_irq();
  while (1) {}
}
```

### 5f. `Core/Src/system_stm32u5xx.c` — System Init (JANGAN TULIS SENDIRI)

> [!CAUTION]
> **File ini sebaiknya TIDAK ditulis manual.** Ambil dari:
> - GitHub: `cmsis_device_u5/Source/Templates/system_stm32u5xx.c`
> - CubeMX generated project: `Core/Src/system_stm32u5xx.c`
>
> File ini berisi inisialisasi clock, FPU, Vector Table yang sangat MCU-specific.

---

## Step 6: Membuat Makefile {#step-6-makefile}

### Template Makefile Lengkap:

```makefile
TARGET = firmware
BUILD_DIR = build

# ===== TOOLCHAIN =====
PREFIX = arm-none-eabi-
CC = $(PREFIX)gcc
AS = $(PREFIX)gcc -x assembler-with-cpp
OBJCOPY = $(PREFIX)objcopy
SIZE = $(PREFIX)size

# ===== SOURCES =====
# Aplikasi anda
C_SOURCES = \
Core/Src/main.c \
Core/Src/system_stm32u5xx.c \
Core/Src/stm32u5xx_it.c \
Core/Src/stm32u5xx_hal_msp.c

# HAL Driver — hanya yang dibutuhkan
C_SOURCES += \
Drivers/STM32U5xx_HAL_Driver/Src/stm32u5xx_hal.c \
Drivers/STM32U5xx_HAL_Driver/Src/stm32u5xx_hal_cortex.c \
Drivers/STM32U5xx_HAL_Driver/Src/stm32u5xx_hal_gpio.c \
Drivers/STM32U5xx_HAL_Driver/Src/stm32u5xx_hal_rcc.c \
Drivers/STM32U5xx_HAL_Driver/Src/stm32u5xx_hal_rcc_ex.c \
Drivers/STM32U5xx_HAL_Driver/Src/stm32u5xx_hal_pwr.c \
Drivers/STM32U5xx_HAL_Driver/Src/stm32u5xx_hal_pwr_ex.c \
Drivers/STM32U5xx_HAL_Driver/Src/stm32u5xx_hal_flash.c \
Drivers/STM32U5xx_HAL_Driver/Src/stm32u5xx_hal_flash_ex.c \
Drivers/STM32U5xx_HAL_Driver/Src/stm32u5xx_hal_exti.c \
Drivers/STM32U5xx_HAL_Driver/Src/stm32u5xx_hal_dma.c \
Drivers/STM32U5xx_HAL_Driver/Src/stm32u5xx_hal_dma_ex.c

ASM_SOURCES = startup/startup_stm32u5a9njhxq.s

# ===== INCLUDES =====
C_INCLUDES = \
-ICore/Inc \
-IDrivers/STM32U5xx_HAL_Driver/Inc \
-IDrivers/CMSIS/Device/ST/STM32U5xx/Include \
-IDrivers/CMSIS/Include

# ===== MCU FLAGS =====
# Sesuaikan dengan core MCU anda:
#   Cortex-M0/M0+: -mcpu=cortex-m0
#   Cortex-M3:     -mcpu=cortex-m3
#   Cortex-M4:     -mcpu=cortex-m4 -mfloat-abi=hard -mfpu=fpv4-sp-d16
#   Cortex-M7:     -mcpu=cortex-m7 -mfloat-abi=hard -mfpu=fpv5-sp-d16
#   Cortex-M33:    -mcpu=cortex-m33 -mfloat-abi=soft (atau hard jika pakai FPU)
MCU = -mcpu=cortex-m33 -mthumb -mfloat-abi=soft

# ===== DEFINES =====
# Format: -DSTM32<family><variant>
# Contoh: -DSTM32F446xx, -DSTM32F103xB, -DSTM32U5A9xx
C_DEFS = -DUSE_HAL_DRIVER -DSTM32U5A9xx

# ===== COMPILER FLAGS =====
CFLAGS = $(MCU) $(C_DEFS) $(C_INCLUDES) -O0 -Wall -g -gdwarf-2 \
         -ffunction-sections -fdata-sections -std=gnu11
ASFLAGS = $(MCU) -Wall -g -gdwarf-2

# ===== LINKER =====
LDSCRIPT = linker/STM32U5A9NJHXQ_FLASH.ld
LDFLAGS = $(MCU) -T$(LDSCRIPT) -Wl,-Map=$(BUILD_DIR)/$(TARGET).map \
          -Wl,--gc-sections -specs=nano.specs -specs=nosys.specs -lm

# ===== BUILD RULES =====
OBJECTS = $(addprefix $(BUILD_DIR)/,$(notdir $(C_SOURCES:.c=.o)))
vpath %.c $(sort $(dir $(C_SOURCES)))
OBJECTS += $(addprefix $(BUILD_DIR)/,$(notdir $(ASM_SOURCES:.s=.o)))
vpath %.s $(sort $(dir $(ASM_SOURCES)))

all: $(BUILD_DIR)/$(TARGET).elf $(BUILD_DIR)/$(TARGET).hex $(BUILD_DIR)/$(TARGET).bin
	$(SIZE) $(BUILD_DIR)/$(TARGET).elf

$(BUILD_DIR)/%.o: %.c | $(BUILD_DIR)
	$(CC) -c $(CFLAGS) $< -o $@

$(BUILD_DIR)/%.o: %.s | $(BUILD_DIR)
	$(AS) -c $(ASFLAGS) $< -o $@

$(BUILD_DIR)/$(TARGET).elf: $(OBJECTS)
	$(CC) $(OBJECTS) $(LDFLAGS) -o $@

$(BUILD_DIR)/%.hex: $(BUILD_DIR)/%.elf
	$(OBJCOPY) -O ihex $< $@

$(BUILD_DIR)/%.bin: $(BUILD_DIR)/%.elf
	$(OBJCOPY) -O binary -S $< $@

$(BUILD_DIR):
	mkdir $@

clean:
	rmdir /S /Q $(BUILD_DIR) 2>nul || true

flash: $(BUILD_DIR)/$(TARGET).bin
	STM32_Programmer_CLI -c port=SWD -w $< 0x08000000 -v -rst

.PHONY: all clean flash
```

### Key Things yang HARUS Disesuaikan:

```diff
  Hal yang harus di-customize per project:
  
  1. MCU flags (-mcpu, -mfloat-abi, -mfpu)
  2. C_DEFS (-DSTM32xxxx)
  3. LDSCRIPT (path ke linker script)
  4. ASM_SOURCES (nama startup file)
  5. C_SOURCES (tambah/kurangi HAL modules)
  6. C_INCLUDES (sesuaikan family path)
```

---

## Step 7: Build, Flash, dan Debug {#step-7-build-flash}

### Build:
```bash
make clean
make
```

Output yang diharapkan:
```
arm-none-eabi-size build/firmware.elf
   text    data     bss     dec     hex filename
  11160       9    1572   12741    31c5 build/firmware.elf
```

### Flash ke Board:
```bash
make flash
```

Atau manual dengan STM32CubeProgrammer:
```bash
STM32_Programmer_CLI -c port=SWD -w build/firmware.bin 0x08000000 -v -rst
```

### Debug dengan GDB + OpenOCD (Opsional):

Install [OpenOCD](https://openocd.org/), lalu:

```bash
# Terminal 1: Start OpenOCD server
openocd -f interface/stlink.cfg -f target/stm32u5x.cfg

# Terminal 2: Connect GDB
arm-none-eabi-gdb build/firmware.elf
(gdb) target remote :3333
(gdb) monitor reset halt
(gdb) load
(gdb) continue
```

---

## Tips dan Troubleshooting {#tips}

### Checklist Sebelum Build

- [ ] `stm32u5xx_hal_conf.h` ada di `Core/Inc/` dan semua module yang diperlukan di-enable
- [ ] Nama define MCU (`-DSTM32U5A9xx`) sesuai dengan device header di `Drivers/CMSIS/Device/ST/STM32U5xx/Include/`
- [ ] Startup file sesuai varian MCU
- [ ] Linker script punya ukuran Flash dan RAM yang benar
- [ ] `system_stm32u5xx.c` dari sumber resmi (bukan tulis manual)
- [ ] `SysTick_Handler()` memanggil `HAL_IncTick()`

### Error Umum dan Solusi

| Error | Penyebab | Solusi |
|---|---|---|
| `stm32u5xx_hal_conf.h: No such file` | File belum dibuat | Buat file di `Core/Inc/` |
| `undefined reference to HAL_GPIO_Init` | HAL GPIO source belum di-link | Tambah `stm32u5xx_hal_gpio.c` ke `C_SOURCES` di Makefile |
| `HAL_Delay() hangs forever` | `SysTick_Handler` tidak memanggil `HAL_IncTick()` | Periksa `stm32u5xx_it.c` |
| `HardFault after reset` | Vector table salah, RAM size salah, atau power not configured | Periksa startup file, linker script, dan `SystemPower_Config()` |
| LED tidak menyala | Pin salah, clock GPIO belum di-enable, atau power rail mati | Periksa schematic, pastikan `__HAL_RCC_GPIOx_CLK_ENABLE()` |

### STM32CubeMX sebagai "Reference Generator"

> [!TIP]
> Anda bisa menggunakan **STM32CubeMX** (tanpa CubeIDE) hanya sebagai **reference generator**:
> 1. Konfigurasikan pin dan clock di CubeMX
> 2. Generate project dengan toolchain **Makefile**
> 3. Pelajari kode yang di-generate (clock config, GPIO init, power config)
> 4. Copy ke project manual anda
>
> Ini sangat berguna untuk **clock configuration** yang kompleks — CubeMX punya GUI clock tree yang memudahkan kalkulasi PLL dividers.

### Perbedaan Antar Keluarga STM32

| Keluarga | Core | HAL Prefix | Contoh Define | Catatan |
|---|---|---|---|---|
| STM32F0 | Cortex-M0 | `stm32f0xx` | `-DSTM32F030x6` | Paling sederhana |
| STM32F1 | Cortex-M3 | `stm32f1xx` | `-DSTM32F103xB` | "Blue Pill" |
| STM32F4 | Cortex-M4F | `stm32f4xx` | `-DSTM32F446xx` | Populer, FPU |
| STM32F7 | Cortex-M7 | `stm32f7xx` | `-DSTM32F746xx` | Cache, DMA2D |
| STM32H7 | Cortex-M7 | `stm32h7xx` | `-DSTM32H743xx` | Dual-core variant |
| STM32L4 | Cortex-M4F | `stm32l4xx` | `-DSTM32L476xx` | Low power |
| STM32U5 | Cortex-M33 | `stm32u5xx` | `-DSTM32U5A9xx` | Ultra-low power, TrustZone |
| STM32G4 | Cortex-M4F | `stm32g4xx` | `-DSTM32G474xx` | Mixed-signal |

Untuk setiap keluarga, cukup ganti:
1. Folder `Drivers/` dengan versi family yang sesuai
2. Define `-DSTM32xxxx` di Makefile
3. MCU flags (`-mcpu`, `-mfpu`)
4. Startup file dan linker script
