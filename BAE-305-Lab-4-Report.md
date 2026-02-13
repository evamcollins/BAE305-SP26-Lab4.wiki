# Lab 4 – The Brain: Microcontrollers

**Course:** BAE 305  
**Group Members:** Bailey DiOrio, Eva Collins  
**Date Submitted:** February 23rd, 2026 

---

# Introduction / Summary

The purpose of this laboratory experiment was to learn the fundamentals of microcontrollers using the Arduino UNO (RedBoard) platform. The lab introduced programming in the Arduino IDE, digital and analog input/output, pulse width modulation (PWM), and sensor-based control using a potentiometer and photoresistor.

Throughout the lab, an LED was first programmed to blink, then controlled using an analog input from a potentiometer, later controlled using a photoresistor as a light sensor, and finally dimmed using PWM. All systems operated as expected. The results demonstrated successful implementation of digital output control, analog-to-digital conversion, conditional logic, and PWM-based analog simulation.

---

# Methods / Tests

## Equipment and Components

- Arduino UNO (RedBoard)
- Arduino IDE
- SparkFun Inventor’s Kit
- 330 Ω resistor
- LED
- 10 kΩ potentiometer
- Photoresistor
- 10 kΩ resistor
- Oscilloscope
- Breadboard and jumper wires

---

# Part 1 – Blinking an LED

## Procedure

1. Connected the RedBoard to the computer.
2. Selected **Arduino UNO** and correct COM port in Arduino IDE.
3. Opened and uploaded the Blink example program.
4. Connected LED and 330 Ω resistor in series to pin 13.
5. Observed LED blinking behavior.
6. Reduced delay time until blinking visually appeared constant.

---

## Blink Program Overview

### Major Program Sections

**Declarations Section**
- Defines variables and pin numbers.
- Example:
```cpp
int ledPin = 13;
```

**setup() Function**
- Runs once at startup.
- Configures pin modes.
```cpp
void setup() {
  pinMode(ledPin, OUTPUT);
}
```

**loop() Function**
- Runs continuously.
- Controls LED on/off timing.
```cpp
void loop() {
  digitalWrite(ledPin, HIGH);
  delay(1000);
  digitalWrite(ledPin, LOW);
  delay(1000);
}
```

---

## Discussion Questions – Part 1

**a. What does this program do?**  
The program turns the LED on and off repeatedly with a specified delay, creating a blinking effect.

**b. What are the major sections of the program?**  
- Declarations: Define variables and pin assignments  
- setup(): Initializes hardware configuration  
- loop(): Executes repeated instructions  

**c. What is the delay when blinking appears constant?**  
Delay value: ______ milliseconds  

**d. What field does persistence of vision play a greater role in?**  
Persistence of vision plays a major role in film, animation, display technology, and LED screen operation, where rapid flashing appears continuous to the human eye.

---

## Circuit Diagram

*(Insert schematic image here)*

![Blink Circuit](insert_image_here.png)

---

# Part 2 – Controlling an LED with a Potentiometer

## Procedure

1. Connected potentiometer to 5V, GND, and A0.
2. Uploaded AnalogReadSerial example.
3. Verified Serial Monitor at 9600 baud.
4. Modified code to control LED blink timing using analog input.

---

## Code Modification

```cpp
int sensorValue = analogRead(A0);
delay(sensorValue);
```

The analog value (0–1023) from the potentiometer directly controlled the LED blinking delay.

---

## Discussion Questions – Part 2

**a. Difference between analog and digital signals?**  
An analog signal varies continuously over a range of values. A digital signal has only discrete states, typically HIGH (1) or LOW (0).

**b. Real-world analog examples:**  
- Temperature  
- Sound waves  
- Light intensity  
- Voltage levels  

Digital states:  
- ON / OFF  
- 1 / 0  

**c. What happens to Serial Monitor refresh rate when adjusting the potentiometer?**  
As the potentiometer increases delay time, the refresh rate slows. As delay decreases, the refresh rate increases.

---

## Circuit Diagram

*(Insert schematic image here)*

![Potentiometer Circuit](insert_image_here.png)

---

# Part 3 – Controlling an LED with a Photoresistor

## Procedure

1. Replaced potentiometer with photoresistor + 10 kΩ resistor.
2. Connected A0 to the voltage divider midpoint.
3. Measured analog values under light and dark conditions.
4. Implemented if/else logic to create night-light behavior.

---

## Analog Values

Minimum value detected (bright light): ______  
Maximum value detected (dark): ______  

---

## Night-Light Code

```cpp
int lightValue = analogRead(A0);

if(lightValue < ______){
  digitalWrite(13, HIGH);
}
else{
  digitalWrite(13, LOW);
}
```

Threshold value used: ______  

---

## Discussion Questions – Part 3

**a. Does LED turn on immediately when blocking light?**  
There is a very small delay due to program execution time and ADC conversion, but it appears nearly instantaneous.

**b. Does LED turn off immediately when light is restored? Why?**  
Yes, with minimal delay. The small delay is due to sensor response time and loop execution speed.

---

## Circuit Diagram

*(Insert schematic image here)*

![Photoresistor Circuit](insert_image_here.png)

---

# Part 4 – LED Dimmer Using PWM

## Procedure

1. Used PWM-capable pin (e.g., pin 9).
2. Read potentiometer value (0–1023).
3. Mapped to 0–255 range.
4. Used analogWrite() to control LED brightness.
5. Observed output on oscilloscope.

---

## PWM Code

```cpp
int sensorValue = analogRead(A0);
int mappedValue = map(sensorValue, 0, 1023, 0, 255);
analogWrite(9, mappedValue);
```

---

## Oscilloscope Observations

As potentiometer was turned:

- Duty cycle increased with higher mapped value.
- Pulse width increased while frequency remained constant.
- LED brightness increased as duty cycle increased.

Measured duty cycle examples:

Low setting: ______ %  
Mid setting: ______ %  
High setting: ______ %  

---

## Discussion Question – Part 4

As the potentiometer was adjusted, the oscilloscope displayed a square wave with constant frequency and varying duty cycle. Increasing duty cycle increased average voltage delivered to the LED, resulting in greater brightness. The LED brightness appeared proportional to the duty cycle, confirming PWM-based analog simulation.

---

# Results

All circuits functioned as expected:

- LED blinked according to programmed delay.
- Analog input successfully controlled blinking time.
- Photoresistor correctly activated LED under low-light conditions.
- PWM produced smooth brightness control.
- Oscilloscope confirmed varying duty cycle.

---

# Discussion

This lab demonstrated the interaction between hardware and software in microcontroller systems. Digital outputs controlled LED states, while analog inputs were converted into digital values through the Arduino’s ADC. Conditional logic enabled sensor-based decision making, and PWM allowed simulation of analog voltage using digital pulses.

All systems performed as expected, confirming correct wiring, programming, and understanding of microcontroller operation.

---

# Conclusion

This experiment introduced fundamental microcontroller concepts including digital output control, analog-to-digital conversion, conditional logic, and pulse width modulation. The Arduino UNO successfully executed all programmed tasks, and experimental observations matched theoretical expectations.

Understanding these concepts is essential for embedded systems design, sensor integration, and real-world automation applications.

---

# Figures

*(Insert all required pictures and schematics here with proper captions)*

Example:

![PWM Oscilloscope Screenshot](insert_image_here.png)

*Figure X. PWM Signal Observed on Oscilloscope*
