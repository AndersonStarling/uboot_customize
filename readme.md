# U-Boot Customization Project

## Overview
This project explores **customizing and extending U-Boot**, with a particular focus on the **SPL (Secondary Program Loader)** stage.  
It is designed as a learning and practical exercise for BSP (Board Support Package) development, aiming to strengthen skills in bootloader internals, hardware bring-up, and secure boot concepts.

The project includes experiments from **basic logging** to **advanced secure boot integration**.

---

## Features & Goals

### 🔹 Basic Level
- **Enable SPL Debug Logging**  
  - Configure `CONFIG_DEBUG_UART` and `CONFIG_SPL_SERIAL`.  
  - Print early debug messages before U-Boot proper runs.  
  - Helps understand the SPL init flow (clock, pinmux, RAM init).

- **Custom SPL Banner**  
  - Modify SPL to print a custom message at boot.  
  - Practice navigating SPL code paths and build process.

---

### 🔹 Intermediate Level
- **Custom Loader in SPL**  
  - Extend SPL to load and run a custom binary (e.g., `hello.bin`) from SD card.  
  - Reinforces knowledge of `spl_load_image()` and image loading.

- **Minimal SPL Build**  
  - Build SPL with the smallest possible size (e.g., 32 KB).  
  - Disable unused configs (`CONFIG_SPL_xxx`).  
  - Practice footprint optimization.

---

### 🔹 Advanced Level
- **Custom DRAM Init**  
  - Modify DDR init sequence in SPL (e.g., timing, size).  
  - On boards like BeagleBone Black (AM335x), SPL must init DDR3.  
  - Builds skills in datasheet reading and DDR porting.

- **Dual Boot Logic in SPL**  
  - Add logic for SPL to choose boot media (SD/eMMC) via GPIO/strap pins.  
  - Reflects real-world designs where flexible boot sources are required.

- **Secure SPL**  
  - Integrate SHA256/signature verification before loading U-Boot proper.  
  - Combines secure boot background with BSP expertise.

---

## Target Boards
- **BeagleBone Black (AM335x)** – supports SPL and DDR init.
- **QEMU** – for simulation (note: some platforms may not use SPL).
- Other ARM-based dev boards (with DDR init in SPL).

---

## Learning Outcomes
- Deeper understanding of **bootloader internals** (SPL → U-Boot proper).  
- Hands-on experience with **low-level board bring-up**.  
- Practice in **footprint optimization** and **memory constraints**.  
- Apply **secure boot knowledge** into BSP development.

---

## Next Steps
- Add CI/CD workflow for automated SPL builds.  
- Extend project with **Linux kernel handoff** after U-Boot proper.  
- Document board-specific notes (e.g., DDR config for AM335x).










