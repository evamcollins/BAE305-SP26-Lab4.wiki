![alt](url)# Lab 4 – The Brain: Microcontrollers

**Group Members:** Bailey DiOrio, Eva Collins  
**Date Submitted:** February 23rd, 2026  

---

# Introduction

The purpose of this laboratory experiment was to learn the fundamentals of microcontrollers using the Arduino UNO platform. The lab introduced programming in the Arduino IDE, digital and analog input/output, pulse width modulation (PWM), and sensor-based control using a potentiometer and photoresistor.

Throughout the lab, an LED was first programmed to blink, then controlled using an analog input from a potentiometer, later controlled using a photoresistor as a light sensor, and finally dimmed using PWM. The results demonstrated successful implementation of digital output control, analog-to-digital conversion (ADC), conditional logic, and PWM-based analog simulation.

---

# Methods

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
2. Selected Arduino UNO and correct COM port in Arduino IDE.  
3. Opened and uploaded the Blink example program.  
4. Connected LED and 330 Ω resistor in series to pin 13.  
5. Observed LED blinking behavior.  
6. Reduced delay time until blinking visually appeared constant.  

---

## Blink Program Overview

### Major Program Sections

**Declarations Section**  
The built-in Blink example uses the predefined constant `LED_BUILTIN`, which corresponds to digital pin 13 on the Arduino UNO.

**setup() Function**  
Runs once when the board is powered or reset. Configures the LED pin as an output.

```cpp
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}
```

**loop() Function**  
Runs continuously and turns the LED on and off with a delay.

```cpp
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(10);
  digitalWrite(LED_BUILTIN, LOW);
  delay(10);
}
```

---

## Discussion Questions – Part 1

**a. What does this program do?**  
The program continuously turns the LED on and off using digital HIGH and LOW signals with a specified delay, creating a blinking effect.

**b. What are the major sections of the program?**  
- setup(): Initializes hardware configuration  
- loop(): Executes repeated instructions  

**c. What is the delay when blinking appears constant?**  
Delay value: approximately **10 milliseconds**

At this delay, the LED appears continuously on due to persistence of vision.

**d. What field does persistence of vision play a greater role in?**  
Persistence of vision plays a major role in film, animation, display technology, and LED screen operation, where rapidly flashing images appear continuous to the human eye.

---

## Circuit Diagram

*(Insert schematic image here)*

![Blink Circuit](insert_image_here.png)

---

# Part 2 – Controlling an LED with a Potentiometer

## Procedure

1. Connected potentiometer to 5V, GND, and A0.  
2. Uploaded the AnalogReadSerial example program.  
3. Verified Serial Monitor at 9600 baud.  
4. Modified code so that the analog input controlled LED blink timing.  

---

## Code Modification

```cpp
void setup() {
  Serial.begin(9600);
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  int sensorValue = analogRead(A0);
  Serial.println(sensorValue);
  delay(1);

  digitalWrite(LED_BUILTIN, HIGH);
  delay(sensorValue);
  digitalWrite(LED_BUILTIN, LOW);
  delay(sensorValue);
}
```

The analog value (0–1023) from the potentiometer directly controlled the LED blinking delay. Larger potentiometer values resulted in longer delays and slower blinking.

---

## Discussion Questions – Part 2

**a. Difference between analog and digital signals?**  
An analog signal varies continuously over a range of values. A digital signal consists of discrete states, typically HIGH (5 V) or LOW (0 V).

**b. Real-world analog examples:**  
- Temperature  
- Sound waves  
- Light intensity  
- Battery voltage  

Digital states:  
- ON / OFF  
- 1 / 0  

**c. What happens to Serial Monitor refresh rate when adjusting the potentiometer?**  
When the potentiometer increases the delay value, the loop executes more slowly, so the Serial Monitor updates at a slower rate. When the delay decreases, the loop executes faster and the Serial Monitor refresh rate increases. This occurs because the delay() function pauses program execution.

---

## Circuit Diagram

*(Insert schematic image here)*

![Potentiometer Circuit](insert_image_here.png)

---

# Part 3 – Controlling an LED with a Photoresistor

## Procedure

1. Replaced potentiometer with a photoresistor and 10 kΩ resistor forming a voltage divider.  
2. Connected A0 to the midpoint of the voltage divider.  
3. Measured analog values under light and dark conditions.  
4. Implemented if/else logic to create night-light behavior.  

---

## Analog Values

Minimum value detected (dark): 174  
Maximum value detected (bright light): 1007  
[text](
![IMG_7234](https://github.com/user-attachments/assets/be77bb4f-8cae-4154-a854-b5f9ed10ce3b)
ur
![IMG_7235](https://github.com/user-attachments/assets/7f8feb05-a812-4137-b47b-804025451dcc)
l)
![alt](url)
---

## Night-Light Code

```cpp
void setup() {
  Serial.begin(9600);
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  int sensorValue = analogRead(A0);
  Serial.println(sensorValue);
  delay(1);

  if (sensorValue < 500) {
    digitalWrite(LED_BUILTIN, HIGH);
  } 
  else {
    digitalWrite(LED_BUILTIN, LOW);
  }
}
```

Threshold value used: **500**

When the measured light value dropped below 500 (darker condition), the LED turned on. When above 500 (brighter condition), the LED turned off.

---

## Discussion Questions – Part 3

**a. Does LED turn on immediately when blocking light?**  
Yes, the LED turns on almost immediately. The only delay present is the short execution time of the loop and the 1 ms delay, which is not noticeable to the human eye.

**b. Does LED turn off immediately when light is restored? Why?**  
Yes. The LED turns off almost instantly once the sensor value exceeds the threshold. The rapid response occurs because the microcontroller continuously reads the analog input and executes the conditional statement every loop cycle.

---

## Circuit Diagram

*(Insert schematic image here)*

![Photoresistor Circuit](insert_image_here.png)

---

# Part 4 – LED Dimmer Using PWM

## Procedure

1. Used PWM-capable pin 9.  
2. Read potentiometer value (0–1023).  
3. Mapped value to 0–255 range.  
4. Used analogWrite() to control LED brightness.  
5. Observed output on oscilloscope.  

---

## PWM Code

```cpp
void setup() {
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(A0);
  Serial.println(sensorValue);
  delay(1);

  int mappedValue = map(sensorValue, 0, 1023, 0, 255);
  analogWrite(9, mappedValue);
}
```

The `map()` function scales the 10-bit ADC input (0–1023) to the 8-bit PWM resolution (0–255).

---

## Oscilloscope Observations

As the potentiometer was turned:

- Frequency of the square wave remained constant.  
- Duty cycle increased as mappedValue increased.  
- Pulse width increased while period remained constant.  
- LED brightness increased as duty cycle increased.  

Measured duty cycle examples:

Low setting: approximately 10–15 %  
Mid setting: approximately 50 %  
High setting: approximately 85–95 %  

---

# Results

All circuits functioned as expected:

- LED blinked according to programmed delay.  
- Analog input successfully controlled blinking time.  
- Photoresistor correctly activated LED under low-light conditions.  
- PWM produced smooth brightness control.  
- Oscilloscope confirmed constant frequency with varying duty cycle.  

---

# Discussion

From this lab, we were able to understand how a microcontroller can control digital inputs and outputs. By programming the board and testing different configurations, we saw how the microcontroller reads input signals (such as button presses) and produces outputs (such as turning on LEDs). This helped answer the main question of how microcontrollers process input signals and use them to control external components.

The results showed that the code directly affects how the hardware behaves. If the wiring or code was incorrect, the circuit did not work as expected. Once corrected, the system performed consistently. This demonstrates how both hardware setup and software logic must work together for the system to function properly. We also learned how timing delays and control structures influence system behavior. 

---

# Conclusion

The most important thing learned from this lab is how microcontrollers interact with external components using programmed instructions. We learned how to configure input and output pins, write code to control them, and troubleshoot issues when the system did not behave correctly.

Overall, this lab strengthened our understanding of how software and hardware integrate in embedded systems. It also provided hands-on experience with debugging, wiring, and programming, which are essential skills in microcontroller-based design.