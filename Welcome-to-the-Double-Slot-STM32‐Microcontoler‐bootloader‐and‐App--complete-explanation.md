# tesso
 tesso burglar alarm
 
# Dual-Bank Flash Bootloader & OTA System (STM32F103RE)

---

## Overview

This document describes a **dual-slot (A/B) flash architecture** implemented on **STM32F103RE (512 KB Flash)**.
It supports **safe OTA updates**, **automatic rollback**, and **crash recovery**, ensuring the device is never bricked.

---

## Flash Memory Layout

| Region     | Address Range              | Size  |
|------------|----------------------------|-------|
| Bootloader | 0x08000000 – 0x08007FFF    | 32 KB |
| Slot A     | 0x08008000 – 0x08037FFF    | 192 KB |
| Slot B     | 0x08038000 – 0x08067FFF    | 192 KB |
| Metadata   | 0x0807F800 – 0x0807FFFF    | 2 KB |
| **Total**  |                            | **512 KB** |

---

## Design Principles

- Two identical application slots (A & B)
- Only one slot is active at a time
- Updates are written to the inactive slot
- Bootloader decides which slot to boot
- Automatic rollback on repeated crashes

### Benefits

- Safe updates (no overwrite of running firmware)
- Automatic recovery after failed updates
- No device bricking
- Atomic firmware switching

---

## Boot Sequence

```mermaid
flowchart TD
    A[Power On]
    B[Read Metadata]
    C[Check Reset Reason]
    D{Crash Count >= 3?}
    E[Switch Slot - Rollback]
    F[Validate Slot]
    G[Jump to Application]

    A --> B --> C --> D
    D -- Yes --> E --> F
    D -- No --> F
    F --> G
```
---

## Safety Features

- Watchdog crash detection (rollback after 3 crashes)
- Dual-slot redundancy
- CRC16 (packet) and CRC32 (image)
- Flash readback verification
- Metadata CRC protection

---

## OTA Packet Format

```
[Magic(4)] [Start(1)] [Type(1)] [Length(2)] [Data(N)] [CRC16(2)]
```

---

## OTA Update Flow

```mermaid
sequenceDiagram
    participant PC as C# App
    participant BL as Bootloader

    PC->>BL: OTA_START_REQ (0x79)
    BL-->>PC: OTA_REQ_HEADER (0x84)
    PC->>BL: OTA_CMD_HEADER (0x02)
    BL-->>PC: ACK (0x80)

    loop Firmware Chunks
        BL-->>PC: OTA_REQ_PROGRAM_CHUNK (0x85)
        PC->>BL: RAW DATA (128 bytes)
    end

    BL-->>PC: FINAL ACK
    BL->>BL: Verify CRC32
    BL->>BL: Update Metadata
    BL->>BL: Jump to New Firmware
```

---

## OTA Detailed Procedure

1. OTA_START_REQ  
2. OTA_REQ_HEADER  
3. OTA_CMD_HEADER (contains magic, version, slot, size, CRC32, fw version)  
4. ACK → erase inactive slot  
5. Repeated raw data chunks (128 bytes)  
6. CRC verification  
7. Metadata update  
8. Jump to new firmware  

---

---

## Bootloader Code Setting

### 1. Modify the linker script based on your needed bootloader size

```ld
MEMORY
{
  RAM    (xrw) : ORIGIN = 0x20000000, LENGTH = 64K
  FLASH  (rx)  : ORIGIN = 0x08000000, LENGTH = 32K  /* before was 512K */
}
```

### 2. Use jump-to-app function → jump to Slot A or Slot B

---

### Utility Functions

```c
uint32_t readWord(uint32_t address)
{
    uint32_t read_data;
    read_data = *(uint32_t*)(address);
    return read_data;
}

bool This_SlotExist(uint32_t addr)
{
    uint8_t emptyCellCount = 0;
    for(uint8_t i = 0; i < 10; i++)
    {
        if(readWord(addr + (i * 4)) == -1)
            emptyCellCount++;
    }

    if(emptyCellCount >= 8)
    {
        Debug_Log("BL: This Slot[%ld] is not valid
", addr);
        return false;
    }

    return true;
}
```

---

### Jump Structure (Author Note: *"I don't know if this works or not"*)

```c
typedef struct
{
    uint32_t stack_addr;      // Initial Stack Pointer (top of RAM)
    void (*func_p)(void);     // Reset Handler (Program Counter)
} JumpStruct;
```

---

### Deinitialization Logic (Critical)

```c
void deinitEverything(void)
{
    // note: first Stop all interrupts
    HAL_TIM_Base_Stop_IT(&htim7);   // stop timer interrupt
    HAL_UART_Abort_IT(&huart2);     // stop UART interrupt

    __disable_irq();

    // De-init specific peripherals used in bootloader
    HAL_UART_DeInit(&huart2);
    HAL_TIM_Base_DeInit(&htim7);
    HAL_CRC_DeInit(&hcrc);

    // Full system de-initialization
    HAL_DeInit();
    HAL_RCC_DeInit();

    // Disable SysTick
    SysTick->CTRL = 0;
    SysTick->LOAD = 0;
    SysTick->VAL  = 0;

    // Clear pending interrupts
    for (uint8_t i = 0; i < 8; i++)
    {
        NVIC->ICER[i] = 0xFFFFFFFF;  // Disable
        NVIC->ICPR[i] = 0xFFFFFFFF;  // Clear pending
    }
}
```

---

### Jump to Application Function

```c
typedef void (*pFunction)(void);

bool Jump_To_App(uint32_t addr)
{
    // Check if the application is there
    if(!This_SlotExist(addr))
    {
        Debug_Log("BL(Jump_To_App): This slot does not exist 0x%08lX
", addr);
        return 0;
    }

    uint32_t appStack;
    uint32_t appResetHandler;
    pFunction appEntry;

    /* Read application stack pointer */
    appStack = *(__IO uint32_t*) addr;

    /* Read reset handler address */
    appResetHandler = *(__IO uint32_t*) (addr + 4);
    appEntry = (pFunction)appResetHandler;

    Debug_Log(
        "BL: Jumping to app at 0x%08lX (SP=0x%08lX, Reset=0x%08lX)
",
        (unsigned long)addr,
        (unsigned long)appStack,
        (unsigned long)appEntry
    );

    /* Basic validation */
    if ((appStack & 0x2FFE0000) != 0x20000000)
    {
        Debug_Log("BL: ERROR - Invalid stack pointer!
");
        return false;
    }

    /* Disable everything */
    deinitEverything();

    /* Set vector table to application */
    SCB->VTOR = addr;

    /* Initialize application's Stack Pointer */
    __set_MSP(*(__IO uint32_t*) addr);

    /* Jump to application reset handler */
    appEntry();
}
```

---

## Notes (Very Important)

**Note 1:**  
If you reserve RAM in your bootloader, that RAM remains engaged while the application runs.
This can cause **lack of RAM** issues in the application.

**Note 2:**  
`__disable_irq()` disables CPU interrupts globally (PRIMASK), **but does NOT stop peripherals**.

Example:
- TIM7 continues counting
- NVIC pending flag is set
- When application enables interrupts → interrupt fires immediately
- Vector table not ready → **HardFault / lockup**

**Solution:**  
Always stop peripherals before jumping:

```c
HAL_TIM_Base_Stop_IT(&htim7);
```

This ensures:
- No pending interrupt
- Clean jump
- Application starts normally

---

## Application Code Setting

### 1. Enable Vector Table Relocation (not nedded, we use real-time relocation during initialisation)

Edit `system_stm32f1xx.c`:

```c
#define USER_VECT_TAB_ADDRESS
```

---

### 2. Linker Script Modification – Slot A

```ld
PROVIDE(_flash_start = ORIGIN(FLASH));//add this line

/* Memories definition */
MEMORY
{
  RAM    (xrw) : ORIGIN = 0x20000000, LENGTH = 64K
  FLASH  (rx)  : ORIGIN = 0x08008000, LENGTH = 192K // edit this line 
}
```

---

### 3. Linker Script Modification – Slot B

```ld
PROVIDE(_flash_start = ORIGIN(FLASH)); // add this line

/* Memories definition */
MEMORY
{
  RAM    (xrw) : ORIGIN = 0x20000000, LENGTH = 64K
  FLASH  (rx)  : ORIGIN = 0x08038000, LENGTH = 192K // edit this line
}
```
### Note: We will generate 2 different linker scripts for the same project
---

### 4. Vector Table Relocation in `main.c`

Add after `SystemClock_Config()`:

```c
extern uint32_t _flash_start;
SCB->VTOR = (uint32_t)&_flash_start;
__enable_irq();
```

---

# STM32CubeIDE – Multiple Linker Script Configuration Guide

## Step 1: Open Project Properties

- Open **STM32CubeIDE**
- In the **Project Explorer** pane (left side), right-click on your project  
  (e.g. `STM32F103RET_TESSO`)
- Select **Properties**  
  → This opens the **Properties** window

---

## Step 2: Manage Build Configurations

1. In the **Properties** window, expand **C/C++ Build**
2. Select **Manage Configurations...**
3. A new window **“Manage Configurations”** opens

---

## Step 3: Create `Debug_SlotA` Configuration

1. In the **Manage Configurations** window, click **New...**
2. In the **Create New Configuration** popup:
   - **Name:** `Debug_SlotA` (exact name, no spaces)
   - **Description:** *(optional)* `Build for Slot A (0x08008000)`
   - **Copy settings from:** `Existing configuration` → `Debug`
3. Click **OK**
4. You now see **Debug_SlotA** in the list

---

## Step 4: Create `Debug_SlotB` Configuration

1. Click **New...** again
2. In the popup:
   - **Name:** `Debug_SlotB`
   - **Description:** *(optional)* `Build for Slot B (0x08038000)`
   - **Copy settings from:** `Debug`
3. Click **OK**
4. You now see both **Debug_SlotA** and **Debug_SlotB**
5. Click **OK** to close **Manage Configurations**

---

## Step 5: Assign Linker Scripts to Each Configuration

### Slot A

1. In the **Properties** window, change **Configuration** to `Debug_SlotA`
2. Go to **C/C++ Build → Settings**
3. Expand **MCU GCC Linker**
4. Select **General**
5. Find **Script file (-T)** and click **Browse...**
6. Select:
   ```
   STM32F103RETX_FLASH_SLOT_A.ld
   ```
7. Click **OK**
8. Click **Apply**

### Slot B

9. Change **Configuration** to `Debug_SlotB`
10. Repeat:
    - **MCU GCC Linker → General → Script file (-T)**
    - Select:
      ```
      STM32F103RETX_FLASH_SLOT_B.ld
      ```
11. Click **Apply and Close**

---

## Step 6: Set Active Configuration and Build

1. Close **Properties**
2. In the top toolbar (next to the hammer icon), click the configuration dropdown
3. Select **Debug_SlotA**
4. Click **Build**
   - Produces:
     ```
     Debug_SlotA/STM32F103RET_TESSO.elf
     ```
     (and `.bin` via post-build)
5. Switch to **Debug_SlotB**
6. Build again → produces Slot B binary

---

## Step 7: Generate `.bin` Files Automatically (Custom Names)

1. Right-click project → **Properties**
2. Go to **C/C++ Build → Settings**
3. Open **Build Steps** tab
4. In **Post-build steps → Command line**, add the command depending on configuration

### Debug_SlotA

```bash
arm-none-eabi-objcopy -O binary "${BuildArtifactFileName}" "${BuildArtifactFileBaseName}_SA.bin"
```

### Debug_SlotB

```bash
arm-none-eabi-objcopy -O binary "${BuildArtifactFileName}" "${BuildArtifactFileBaseName}_SB.bin"
```

5. Click **Apply and Close**

---


# Firmware Update Tool – Capabilities Overview

![C# OTA Tool](https://raw.githubusercontent.com/MEHDI021UK/STM32-Microcontoler-bootloader-and-App/main/csharp%20app.png)

## Main Capabilities

### Firmware Preparation
- Import raw `.bin` files
- Generate signed firmware with header:
  - Magic number
  - Slot
  - Version
  - CRC32
- Auto-detect slot from filename:
  - `*SA.bin` → Slot A
  - `*SB.bin` → Slot B

---

### Serial Communication
- Connect to STM32 via COM port
  - Supported baud rates: `9600`, `115200`
- Real-time monitoring with color-coded logs
- Multi-threaded data processing

---

### OTA Firmware Update
- Complete update workflow:
  - Request
  - Header transfer
  - Data transfer
  - Validation
- Progress tracking with percentage
- Automatic state-machine handling
- Error detection and reporting

---

### Advanced Tools
- Erase metadata and firmware slots
- Custom metadata updates
- Manual command testing
- Firmware specifications viewer

---

### Safety & Validation
- CRC32 calculation (STM32-compatible)
- Packet CRC16 validation
- File size and format validation
- Error code translation

---

## User Workflow

```
Import Raw .bin
→ Configure Header
→ Generate Signed Firmware
→ Connect to Device
→ Flash Firmware
→ Monitor Progress
→ Done
```

---

## Key Features
- One-click firmware signing with auto-calculated CRC32
- Real-time progress tracking during flashing
- Color-coded logs (TX / RX / Raw / Info)
- Advanced testing tools for maintenance
- Thread-safe, non-blocking UI

---

**End**