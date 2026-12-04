# Unit 2: Getting a Stepper Motor Working (A4988 Driver)

## Overview
This is the first step toward our spinning 2D scanner. Before I can make anything scan, I need a motor that can turn an exact amount and stop. I used a stepper motor and an A4988 driver board to make the motor turn one full turn one way, then one full turn back.

## New components & sources
- **HiLetgo A4988 stepper motor driver** (pack of 5). The Arduino can't power the motor by itself, so this board sits in between and does it.
- **Stepper motor** with 4 wires
- **12V power supply** with a barrel jack adapter that has screw terminals. This powers the motor.
- **Elegoo Uno R3**
- I don't really know how to code or wire this kind of thing yet, so I used Claude (AI) to explain the wiring step by step and to write the test code. The code below is AI-written.

### Step 1: Wiring
Claude gave me a wiring diagram, and I followed it:
- D3 → STEP, D2 → DIR
- 5V → VDD, GND → GND
- RST and SLP connected to each other (if you skip this, the motor won't move)
- Motor plug → 2B, 2A, 1A, 1B
- 12V supply → VMOT and GND

### Step 2: Setting the current
The A4988 has a tiny screw on it that controls how much power goes to the motor. If it's set too high, the driver can overheat. I used a small screwdriver to turn it down so it wouldn't get too hot.

### Step 3: Testing
I plugged in the USB, uploaded the code, and plugged in the 12V last. [Write what happened here: did it spin right away, or did you have to fix something?]

### What didn't work (and what I changed)
A classmate's driver burned up during class (photo below). We're not sure exactly what caused it, but it's usually 12V going into the wrong pin. Because of that, I ran the 12V straight to the A4988 instead of through my Arduino, so the 12V never touches the Arduino. I also learned to always plug the 12V in last, unplug it first, and never unplug the motor while it's powered.

## Final build
<img width="5712" height="4284" alt="IMG_3606" src="https://github.com/user-attachments/assets/c34b1248-3403-4224-8516-285cbc605245" />

<img width="5712" height="4284" alt="IMG_3605" src="https://github.com/user-attachments/assets/8a94a662-77d4-40ba-93ed-07a1d9736dba" />

<img width="4032" height="3024" alt="IMG_3604" src="https://github.com/user-attachments/assets/e11200cf-1a84-40b8-b9a5-a7bffe7ad97f" />

```cpp
const int dirPin = 2;
const int stepPin = 3;
const int stepsPerRev = 200;  // 200 steps = one full turn

void setup() {
  pinMode(stepPin, OUTPUT);
  pinMode(dirPin, OUTPUT);
}

void loop() {
  digitalWrite(dirPin, HIGH);  // spin one way
  for (int i = 0; i < stepsPerRev; i++) {
    digitalWrite(stepPin, HIGH);
    delayMicroseconds(1000);
    digitalWrite(stepPin, LOW);
    delayMicroseconds(1000);
  }
  delay(1000);

  digitalWrite(dirPin, LOW);   // spin the other way
  for (int i = 0; i < stepsPerRev; i++) {
    digitalWrite(stepPin, HIGH);
    delayMicroseconds(1000);
    digitalWrite(stepPin, LOW);
    delayMicroseconds(1000);
  }
  delay(1000);
}
```

## Technical Tidbit: How a stepper motor knows how far to turn
A stepper motor doesn't just spin freely like a normal motor. It moves in small steps. Every time the Arduino sends one pulse to the STEP pin, the motor moves one step, and 200 steps make one full turn. The DIR pin picks which way it goes. That's why it's good for a scanner: I can tell it exactly how far to turn and when to stop.

## Peer Support
Dylan assisted me in building the motor

## Project Plan & Progress

**Overall plan:** The goal is to build a scanner that can "see" the shape of the room around it. An ultrasonic sensor measures distance, and a stepper motor turns the sensor so it can take readings in different directions. First I'm making a 2D scanner that spins in a circle. After that, the plan is to work up to a 3D scanner by adding a second motor that tilts the sensor up and down.

**Where I am:** I got one stepper motor working with the A4988 driver. It turns one full rotation, then back.  Now I'm adding a second motor and a second A4988 driver. Both drivers share the same Arduino and the same 12V power supply, using the rails on the breadboard. 

**Next steps:**
1. Get both motors running at the same time.
2. Mount the ultrasonic sensor on the motor.
3. Have the Arduino take a distance reading after each step, so it builds a map of what's around it.
