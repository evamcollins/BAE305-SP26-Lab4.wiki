# Lab 4 – The Brain: Microcontrollers

**Group Members:** Bailey DiOrio, Eva Collins  
**Date Submitted:** February 23rd, 2026  

---

# Introduction

The purpose of this laboratory experiment was to learn the fundamentals of microcontrollers using the Arduino UNO platform. The lab introduced programming in the Arduino IDE, digital and analog input/output, pulse width modulation (PWM), and sensor-based control using a potentiometer and photoresistor.

Throughout the lab, an LED was first programmed to blink, then controlled using an analog input from a potentiometer, later controlled using a photoresistor as a light sensor, and finally dimmed using PWM. The results demonstrated successful implementation of digital output control, analog-to-digital conversion (ADC), conditional logic, and PWM-based analog simulation.

---

# Methods

## Materials

- A 330 Ω resistor 
- An Oscilloscope   
- A Computer running Arduino IDE
- SparkFun Inventor’s Kit  
  - Redboard
  - Photoresistor 
  - An LED  
  - A 10 kΩ potentiometer  
  - A 10 kΩ resistor  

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

The program continuously turns the LED on and off using digital HIGH and LOW signals with a
specified delay, creating a blinking effect.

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
  delay(1000);
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000);
}
```
Once the program is up and running, the LED began to flash. We then decreased the delay value until the LED stopped blinking. For our group, the delay value was 10ms when it stopped blinking.

---

---

## Circuit Diagram

<img width="300" height="200" alt="IMG_0545" src="https://github.com/user-attachments/assets/4da8e1ab-b261-42a0-8262-569dbfca1690" />

_Figure 1: Circuit Diagram for Part 1_

<img width="236" height="290" alt="Circuit1" src="https://github.com/user-attachments/assets/1274da51-32c5-47d6-affa-bddbb44b4a24" />

_Figure 2: Circuit for Part 1_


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

## Circuit Diagram

<img width="300" height="200" alt="IMG_0546" src="https://github.com/user-attachments/assets/031c18d4-b0e2-4864-95d7-8cb2896f2834" />

_Figure 3: Circuit Diagram for Part 2_

<img width="236" height="290" alt="Circuit2" src="https://github.com/user-attachments/assets/26fd4af1-1fb5-494a-a0f4-35242d3fb2be" />


_Figure 4: Circuit for Part 2_


---

# Part 3 – Controlling an LED with a Photoresistor

## Procedure

1. Replaced potentiometer with a photoresistor in series with a 10 kΩ resistor.
2. Connected the 5V pin to the photoresistor, ground to the resistor, and A0 to the node between them.
3. Measured analog values under light and dark conditions.  
4. Implemented if/else logic to create night-light behavior.  

---

## Analog Values

Minimum value detected (dark): 174  
Maximum value detected (bright light): 1007  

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

## Circuit Diagram

<img width="300" height="200" alt="IMG_0547" src="https://github.com/user-attachments/assets/ea490edf-273a-41a1-b5c9-9a616cd53ad4" />

_Figure 5: Circuit Diagram for Part 3_

<img width="236" height="290" alt="Circuit3" src="https://github.com/user-attachments/assets/ff5b5c9a-3398-4023-a6b2-c26c336260bd" />

_Figure 6: Circuit for Part 3_

---

# Part 4 – LED Dimmer Using PWM

## Procedure

(Same circuit schematic as part 2)
1. Changed LED pin to PWM-capable pin 9.  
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

<img width="236" height="290" alt="Circuit4" src="https://github.com/user-attachments/assets/d90ebe61-5f82-465c-b028-87a2bb0226e1" />

_Figure 7: Circuit for Part 4_

---

# Results*

All of our circuits functioned as expected:

## **Part 1:**

When the delay time was reduced from 1000ms downward, the blinking frequency increased proportionally. The LED appeared continuously illuminated when the delay reached approximately 10 ms. At this delay value, the blinking frequency exceeded the human eye's ability to detect individual flashes due to persistence of vision.

## **Part 2:** 

The potentiometer successfully varied the analog input value read at pin A0. When the potentiometer value increased, the delay time in the LED blinking program increased proportionally, causing the LED to blink more slowly. When the potentiometer was turned toward minimum resistance, the LED blinked rapidly. 

## **Part 3:** 

Replacing the potentiometer with a photoresistor voltage divider allowed the Arduino to measure ambient light intensity. Measured analog values were: 
- Bright Light ~ 1007
- Low Light ~ 174

When the light level dropped below the programmed threshold value (500), the LED turned on. When the light level increased above the threshold, the LED turned off.

<img width="236" height="290" alt="Circuit3" src="https://github.com/user-attachments/assets/ab96a3d3-2058-48e3-abdc-cdfa63479d76" />
<img width="236" height="290" alt="NightLightON1" src="https://github.com/user-attachments/assets/d79001ea-4eac-4d34-8c55-70dcd0cd71d8" />

_Figure 8-9: Measuring Bright/Low Light Values_

<img width="236" height="290" alt="NightLightON" src="https://github.com/user-attachments/assets/f6280fdc-1f3c-4196-ab70-824612b4f51b" />

_Figure 10: Successful Night Light_

## **Part 4:** 

As the potentiometer was rotated, the LED brightness increased smoothly with increasing duty cycle. The LED dimmed as the duty cycle decreased.

## Oscilloscope Observations
When the oscilloscope probe was connected to the PWM output pin:

* The waveform displayed a square wave with constant frequency.
* The pulse width increased as the potentiometer was rotated clockwise.
* The frequency remained constant while the duty cycle varied.
* At 0% duty cycle, the signal remained at 0 V.
* At 100% duty cycle, the signal appeared as a constant 5 V.
* At 50% duty cycle, the waveform showed equal high and low intervals.

The LED brightness corresponded directly to the average voltage of the PWM signal. Higher duty cycles resulted in higher average voltage and increased brightness.

<img width="250" height="200" alt="IMG_7239" src="https://github.com/user-attachments/assets/9ef2128c-2ae9-43a0-89db-a8ff80c5055c" />
<img width="250" height="200" alt="IMG_7240" src="https://github.com/user-attachments/assets/946eb0b6-859e-4dee-9dd1-c8a9ddbbd0fd" />
<img width="250" height="200" alt="IMG_7241" src="https://github.com/user-attachments/assets/cf15e839-6eb9-4833-a837-4231ed89c8bf" />
<img width="250" height="200" alt="IMG_7242" src="https://github.com/user-attachments/assets/368d73db-1173-4024-8d2b-e49eb39136fe" />

_Figures 11-14: Oscilloscope Observations with varying potentiometer values_

--- 

*Photo results could not be captured for several of the parts because the blinking rate cannot be captured on a photograph.

---

# Discussion

## **Discussion Question - Part 1:**

Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking—that is until the light is still blinking but appears to stay constantly illuminated.

a. **What is the value of your delay now**? The LED stopped blinking at a delay value of 10ms
  
b. **What field may this “persistence of vision” play a greater role in?** The "persistence vision" is where the human eye averages rapid flashes into continuous light. This principle is widely used in Television displays, LED screens, and movies & animations.

## **Discussion Question - Part 2:**

a. **What is the difference between an analog and a digital signal?** An analog signal varies continuously over a range of values. A digital signal consists of discrete states, typically HIGH (5 V) or LOW (0 V).


b. **In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?** Some examples that can be described by an analog signal are temperature, sound waves, and light intensity. The two states that can be conveyed by a digital signal are ON (1) and OFF (0).

c. **What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?** When the potentiometer increases the delay value, the loop executes more slowly, so the Serial Monitor updates at a slower rate. When the delay decreases, the loop executes faster and the Serial Monitor refresh rate increases. This occurs because the delay() function pauses program execution.

## Discussion Questions – Part 3

**a. Does LED turn on immediately when blocking light?**  
Yes, the LED turns on almost immediately. The only delay present is the short execution time of the loop and the 1 ms delay, which is not noticeable to the human eye.

**b. Does LED turn off immediately when light is restored? Why?**  
Yes. The LED turns off almost instantly once the sensor value exceeds the threshold. The rapid response occurs because the microcontroller continuously reads the analog input and executes the conditional statement every loop cycle.

## Discussion Questions - Part 4

SEE OSCILLISCOPE OBSERVATIONS IN RESULTS SECTION

---

From this lab, we were able to understand how a microcontroller can control digital inputs and outputs. By programming the board and testing different configurations, we saw how the microcontroller reads input signals (such as button presses) and produces outputs (such as turning on LEDs). This helped answer the main question of how microcontrollers process input signals and use them to control external components.

The results showed that the code directly affects how the hardware behaves. If the wiring or code was incorrect, the circuit did not work as expected. Once corrected, the system performed consistently. This demonstrates how both hardware setup and software logic must work together for the system to function properly. We also learned how timing delays and control structures influence system behavior. 

---

# Conclusion

The most important thing learned from this lab is how microcontrollers interact with external components using programmed instructions. We learned how to configure input and output pins, write code to control them, and troubleshoot issues when the system did not behave correctly.

Overall, this lab strengthened our understanding of how software and hardware integrate in embedded systems. It also provided hands-on experience with debugging, wiring, and programming, which are essential skills in microcontroller-based design. We were able to complete every circuit in this lab with minimal errors and did not run into any significant issues.