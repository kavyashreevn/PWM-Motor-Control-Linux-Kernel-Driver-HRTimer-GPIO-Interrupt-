# PWM-Motor-Control-Linux-Kernel-Driver-HRTimer-GPIO-Interrupt-

This project implements a Linux kernel module that controls a DC motor using PWM (Pulse Width Modulation) on Raspberry Pi GPIO pins.
The driver uses a high-resolution timer (hrtimer) for precise PWM generation and a GPIO interrupt to start/stop the motor using a physical switch.

**Features**

High-precision PWM using hrtimer
Motor start/stop using GPIO interrupt (RISING/FALLING edges)
**Configurable PWM:**
pwm_period_ns (default: 20,000 ns → 50 Hz)
pwm_duty_ns (default: 1,500 ns)
Clean initialization and resource cleanup
Uses Raspberry Pi GPIO 12 (switch) and GPIO 13 (motor output)
Fully implemented using Linux kernel APIs

**Repository Contents**
pwm.c                  → Kernel driver source code
Makefile               → Module build file
BLOCK DIAGRAM.pptx     → System architecture diagram
PWM_MOTOR_DRIVER.pptx  → Project presentation
LICENSE                → GPL-3.0
README.md              → Documentation

**Build Instructions**
Make sure Raspberry Pi kernel headers are installed:
sudo apt install raspberrypi-kernel-headers

Clone and build:

git clone <your-repo-url>
cd PWM-Motor-Control-Linux-Kernel-Driver-HRTimer-GPIO-Interrupt-
make

This will generate:
pwm.ko

**Load the Driver**

With default settings:
sudo insmod pwm.ko

With custom PWM values:

sudo insmod pwm.ko pwm_period_ns=20000 pwm_duty_ns=1500

**Check kernel logs:**
dmesg | tail

**Unload the Driver**
sudo rmmod pwm

**How It Works**
Motor Start
Switch press triggers GPIO interrupt (RISING)
Driver sets motor_running = true
Starts hrtimer for PWM generation
PWM HIGH time = duty cycle
PWM LOW time = period − duty
Motor Stop
Switch release triggers GPIO interrupt (FALLING)
motor_running = false
Timer stops
Motor output GPIO set LOW
Kernel Concepts Used
High-resolution timers (hrtimer)
GPIO handling (input/output)
Interrupt handling (request_irq)
Kernel logging (printk)
Module parameters (module_param)
Proper cleanup (IRQ free + timer cancel)

**Sample Kernel Logs**
PWM Motor Driver: Initialized successfully
PWM Motor Driver: Motor STARTED
PWM Motor Driver: Motor STOPPED
PWM Motor Driver: Unloaded
