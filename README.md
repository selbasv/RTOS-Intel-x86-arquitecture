"# RTOS-Intel-x86-arquitecture" 

# Custom RTOS for Intel x86 Architecture ("Scheduler 0.5")

Graduate-level academic RTOS project co-developed with Javier Perez for Intel x86 hardware (Quark microcontroller) using the `qm_*` microcontroller APIs.

## Modules
* `kernel.h`: Priority-based task scheduler (`MAX_TASKS = 12`), task states (`TASK_READY`, `TASK_RUNNING`, `TASK_WAITING`, `TASK_SUSPENDED`), lifecycle calls (`activate_task`, `chain_task`, `terminate_task`, `wait`), per-task stacks, and x86 context/stack switching.
* `alarm.h`: Periodic PIC timer (`qm_pic_timer`) tick handler, software alarms (`set_alarm`, `refresh_alarm`), and inline x86 assembly interrupt/context handling.
* `mailbox.h`: Bounded mailboxes (`MAX_MAILBOX = 10`) with `SEM_CAN_WRITE` / `SEM_CAN_READ` semaphore signaling and task blocking/unblocking.
* `pwm.h`: 4-channel software GPIO PWM (`GPIO_2`–`GPIO_5` on `QM_GPIO_0`) using alarm-driven up/down tasks and task termination.
* `serial.h`: 4-channel (`A0`–`A3`) GPIO edge-interrupt bit-banged serial receiver that updates PWM duty cycles from received bytes.
* `board.h` & `main.c`: Board definitions and system initialization (`init_pwm`, `init_serial_interrupts`, `init_scheduler`, `init_alarm`, `scheduler`).

## Target & Build Notes
* Target: Intel x86 (`qm_*` SDK / headers).
* Build/run: Archived coursework code; add your toolchain/board build command here if you still have the original Makefile or SDK setup.
