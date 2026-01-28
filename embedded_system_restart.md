# Programmatic Restart on ARM Cortex Embedded Systems

This note summarizes common, portable ways to reboot (reset) an embedded device running an ARM Cortex core. The exact APIs and registers vary by vendor and RTOS, but the concepts below map to most Cortex‑M systems and are a good starting point for Cortex‑A/R as well.

## 1) Use the CMSIS reset helper (Cortex‑M)

On Cortex‑M, CMSIS provides `NVIC_SystemReset()` which triggers a system reset via the System Control Block (SCB). This is the most common, vendor‑agnostic way to reset from firmware:

```c
#include "cmsis_gcc.h"   // or core_cm?.h / cmsis_compiler.h depending on your setup

void reboot_system(void) {
    __disable_irq();     // optional: ensure no new interrupts fire
    NVIC_SystemReset();  // triggers a system reset request
}
```

Under the hood, this typically writes to `SCB->AIRCR` with the key value and `SYSRESETREQ`. You usually should *not* write AIRCR directly unless you fully understand your vendor’s requirements and memory barriers. The CMSIS helper handles the sequence for you.

## 2) Trigger a watchdog reset (portable across vendors)

If a watchdog (WDT/IWDG/WWDG) is enabled, you can deliberately stop “kicking” it or configure it for a short timeout so it expires quickly:

```c
void reboot_via_watchdog(void) {
    watchdog_configure_timeout_ms(50); // vendor/RTOS specific
    while (1) {
        // wait for the watchdog to fire
    }
}
```

This method is often robust, because the watchdog is designed to reset the device from any state. It’s also helpful if you want the reset cause register to indicate a watchdog reset for post‑mortem diagnostics.

## 3) Vendor system reset registers (MCU‑specific)

Many vendors expose a system reset bit in their reset controller or clock control block (e.g., `RCC` on STM32, `SYSRESET` in some NXP parts). Using these registers can be useful when you want extra control (e.g., keep some peripherals powered, or manage reset domains), but it reduces portability:

```c
void vendor_specific_reset(void) {
    // Example: set reset request bit in a vendor reset controller
    // RESET_CTRL->RESET_REQ = 1;
}
```

Always consult the reference manual and confirm the reset domains affected.

## 4) Consider bootloader behavior and reset cause

After reset, your startup code often checks a “reset cause” register to see *why* the reset occurred. If your bootloader or firmware depends on that information, choose the reset method that produces the desired cause (e.g., “software reset” vs. “watchdog reset”). Many MCUs also allow you to pass a “magic value” in RAM or a backup register so the bootloader can detect a requested reboot mode.

## 5) Safety and reliability best practices

* **Disable interrupts** just before reset to avoid new ISRs firing during the reset sequence.
* **Flush logs** if you need debug output, but avoid complex shutdown paths that might hang.
* **Ensure the reset is “hard enough”**: if you need to reset peripherals or clear volatile state, a watchdog reset is often more complete than a soft reset.
* **Avoid deadlocks**: if you rely on RTOS services, the reset path should be minimal and deterministic.

## 6) Cortex‑A/R notes

On Cortex‑A/R systems (often running Linux or an RTOS), a software reboot is typically done via:

* A system call (e.g., `reboot()` in Linux) or a privileged monitor call.
* Writing to a platform’s reset controller registers (SoC‑specific).

If you’re running bare metal on Cortex‑A/R, you’ll need to follow the vendor’s SoC reset controller documentation and possibly involve a secure monitor, depending on your boot chain.

---

**Bottom line:** For Cortex‑M, start with `NVIC_SystemReset()` from CMSIS. If you need a robust, domain‑wide reset or reset cause tracking, use the watchdog. For SoC‑specific needs (reset domains, boot modes), use the vendor reset controller registers.
