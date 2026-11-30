# ESP32

# ESP32 Maker Tutorials & Experiments

### Learn electronics, coding, sensors, and wireless communication — one experiment at a time.

Welcome! This repository is a growing collection of beginner-friendly ESP32 tutorials, experiments, wiring examples, and projects.

You don't need to be an electrical engineer to get started. We'll explore what these little boards can do, learn how to connect components, and build practical projects together.

**The goal:** Learn by making things.

---

## What is an ESP32?

The ESP32 is a programmable microcontroller with built-in Wi-Fi and Bluetooth capabilities. It can read information from sensors, control electronic components, communicate with other devices, and respond to its environment.

Think of it as a small computer that can interact with the physical world.

## What can it control?

| Capability | What it can do | Example project |
|---|---|---|
| LEDs | Switch, dim, and animate lights | Automatic night light |
| RGB LEDs | Control colors and patterns | Color-changing lamp |
| Servos | Control angular movement | Moving wings or a robotic arm |
| DC motors | Control speed and direction with a motor driver | Small moving robot |
| Sensors | Read environmental information | Temperature monitor |
| Relays | Switch compatible external circuits | Automatic lighting |
| Displays | Show information and readings | Mini weather station |
| Speakers | Generate tones or output audio with suitable hardware | Sound-reactive project |
| Wi-Fi | Communicate over a wireless network | Phone-controlled device |
| Bluetooth | Exchange data with compatible devices | Wireless control |
| ESP-NOW | Send messages directly between ESP32 boards | Wireless sensor network |

**Important:** The ESP32 sends control signals. Motors, servos, relays, and other higher-current devices often need separate power supplies and driver circuits. Never power a large motor or servo directly from a GPIO pin.

---

## Sensors: Give Your Projects the Ability to Detect Things

Sensors allow an ESP32 to collect information about its surroundings.

| Sensor | What it detects | Example |
|---|---|---|
| PIR motion sensor | Movement from warm bodies | Automatic light |
| HC-SR04 ultrasonic | Distance | Parking distance indicator |
| DHT22 | Temperature and humidity | Room monitor |
| BME280 | Temperature, humidity, pressure | Weather station |
| LDR / photoresistor | Light intensity | Automatic night light |
| Capacitive soil moisture | Soil moisture | Plant monitor |
| Sound sensor | Sound level or changes | Sound-reactive LEDs |
| MPU6050 | Acceleration and rotation | Tilt-controlled device |
| Capacitive touch | Touch input | Touch-activated light |

Some sensors connect directly to GPIO pins, while others communicate through I²C, SPI, or other interfaces. Check each sensor's voltage and wiring requirements before connecting it.

---

## Projects We'll Explore

### 01 — Getting Started
- Install Arduino IDE.
- Connect and identify your ESP32.
- Upload your first program.
- Blink an LED.
- Understand GPIO pins.

### 02 — Lights and Outputs
- Control individual LEDs.
- Create fading lights using PWM.
- Control RGB LEDs.
- Explore addressable LED strips.

### 03 — Sensors and Inputs
- Detect motion.
- Measure temperature and humidity.
- Measure distance.
- Detect light levels.
- Experiment with touch sensors.

### 04 — Motors and Movement
- Move a servo.
- Control servo speed and position.
- Explore DC motors and motor drivers.
- Build simple mechanical experiments.

### 05 — Wireless Communication
- Create a Wi-Fi access point.
- Control an ESP32 from a phone.
- Host a simple webpage.
- Send messages between two ESP32 boards using ESP-NOW.
- Explore Bluetooth communication.

### 06 — More Advanced Experiments
- Combine multiple sensors.
- Create automated responses.
- Send sensor data to a computer.
- Connect ESP32 projects to Python.
- Explore battery-powered projects and deep sleep.

---

## Hardware: My Starter Kit

This is the kit I'm using for many of these experiments.

**Lonely Binary ESP32 3-Pack with IPEX Antennas and Expansion Bases**

Includes:
- Three ESP32 development boards.
- External antennas.
- Expansion bases, including screw-terminal options.
- USB-C data cable.
- Storage container.

[View the ESP32 kit on Amazon](https://www.amazon.com/dp/B0FRXZD6VC)

*Your exact expansion base and pin availability may vary depending on which board or base you're using.*

### Other Components Worth Exploring

These are examples of components you may see in the tutorials:

- Breadboards and jumper wires
- LEDs and resistors
- SG90 servo motors
- PIR motion sensors
- DHT22 temperature sensors
- Ultrasonic distance sensors
- Capacitive soil moisture sensors
- OLED displays
- MOSFETs and motor drivers
- Power supplies and batteries
- Multimeters

---

## Helpful Learning Resources

### ESP32 and Microcontrollers

- [Lonely Binary ESP32 Learning Hub](https://learn.lonelybinary.com/esp32)
- [Lonely Binary Learning Library](https://learn.lonelybinary.com/)
- [Lonely Binary ESP32 GitHub Tutorials](https://github.com/lonelybinary/ESP32)
- [Espressif ESP32-WROOM-32UE Datasheet](https://documentation.espressif.com/esp32-wroom-32e_esp32-wroom-32ue_datasheet_en.html)

### Coding and Development

- [Arduino Documentation](https://docs.arduino.cc/)
- [Espressif Documentation](https://docs.espressif.com/)
- [Wokwi — Online Electronics Simulator](https://wokwi.com/)

### Electronics and Components

- [Adafruit Learning System](https://learn.adafruit.com/)
- [SparkFun Tutorials](https://learn.sparkfun.com/)
- [KiCad — Free PCB Design Software](https://www.kicad.org/)

---

## My Other Tutorials and Repositories

Explore my other experiments and projects:

- [My other repository — add link here](YOUR-REPOSITORY-LINK)
- [My other repository — add link here](YOUR-REPOSITORY-LINK)

More tutorials and experiments will be added as we go.

---

## A Note for Beginners

You don't have to understand everything before you begin.

Start with one board, one component, and one experiment. Learn what each connection does, understand the code, and build from there.

We'll make mistakes, troubleshoot, experiment, and figure things out together.

**Happy making!**

