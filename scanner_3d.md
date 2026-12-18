# Unit 5: Building a 3D Scanner with Stepper Motors

## Overview
For Unit 5, I built a simple 3D scanner. It uses two stepper motors and an IR distance sensor. The bottom motor turns the sensor left and right, while the top one tilts it up and down. The sensor measures how far away things are at each turning point, or each spot, and the Python program on my laptop turns the points into a data plot, which shows a 3D dot picture. I was able to complete my first motor relatively fast, but my second motor took a lot of time.

## How the scanner works
My scanner has two motors. The bottom motor turns left and right, and the top one tilts up and down. The scanner can scan the distance of objects, and using the Python code, it can map out a dot where each distance touches. The dots can plot out what the shape of the object is.

## What was difficult
The hardest part was getting the bottom motor to start spinning, because my partners and I didn't know that our driver board, which was also the A4988, wasn't working. The entire time, we were just scrambling, writing code, grabbing new motors, and rerouting wires, but instead we could have just changed the driver board (which was apparently broken) and gotten the bottom motor to spin again.

One of the moments where I was really stuck was the wiring. I had my driver board upside down, so my wiring was really complicated and really messy, but if I had just flipped it back upright, everything would have been a lot cleaner and easier.

## Final build
<img width="4284" height="5712" alt="IMG_3657" src="https://github.com/user-attachments/assets/ec03a8d3-3022-4bbc-b4ab-d95c8bb7c539" />

<details>
<summary>Arduino code (written by AI)</summary>

```cpp
// ===== 3D IR SCANNER (starts UP, tilts DOWN) =====
// Bottom motor sweeps left/right (pan), top motor tilts DOWN each row.
// Sends "start", then one line per reading: pan,tilt,distance, then "done".

// ===== PINS =====
const int ENABLE_PIN = 8;
const int PAN_STEP_PIN = 5;    // bottom motor
const int PAN_DIR_PIN  = 4;
const int TILT_STEP_PIN = 3;   // top motor
const int TILT_DIR_PIN  = 2;
const int SENSOR_PIN = A0;     // white sensor wire

// ===== TILT DIRECTION =====
const int TILT_DOWN = LOW;     // if it tilts UP instead, change to HIGH

// ===== SCAN SETTINGS =====
const int PAN_STEPS    = 100;  // 100 steps = half a turn (180 degrees)
const int READ_EVERY   = 4;    // reading every 4 steps (7.2 degrees)
const int TILT_PER_ROW = 5;    // 9 degrees between rows
const int ROWS         = 6;    // keep it even
const int STEP_DELAY   = 10;   // bigger = slower
const int SETTLE_TIME  = 100;  // wait before each reading (ms)
const float DEG_PER_STEP = 1.8;

void stepMotor(int stepPin, int dirPin, int dir, int steps) {
  digitalWrite(dirPin, dir);
  for (int i = 0; i < steps; i++) {
    digitalWrite(stepPin, HIGH);
    delay(STEP_DELAY);
    digitalWrite(stepPin, LOW);
    delay(STEP_DELAY);
  }
}

float readDistanceCm() {
  int sensorValue = analogRead(SENSOR_PIN);
  float voltage = sensorValue * 5.0 / 1023.0;
  if (voltage < 0.4) return -1;          // nothing in range
  return 27.86 * pow(voltage, -1.15);
}

void sendReading(float pan, float tilt) {
  delay(SETTLE_TIME);
  float dist = readDistanceCm();
  Serial.print(pan, 1);
  Serial.print(",");
  Serial.print(tilt, 1);
  Serial.print(",");
  Serial.println(dist, 2);
}

void setup() {
  Serial.begin(9600);
  pinMode(PAN_STEP_PIN, OUTPUT);
  pinMode(PAN_DIR_PIN, OUTPUT);
  pinMode(TILT_STEP_PIN, OUTPUT);
  pinMode(TILT_DIR_PIN, OUTPUT);
  pinMode(ENABLE_PIN, OUTPUT);
  pinMode(SENSOR_PIN, INPUT);
  digitalWrite(ENABLE_PIN, LOW);

  delay(1000);
  Serial.println("start");

  for (int row = 0; row < ROWS; row++) {
    // Top row first (45 degrees up), going down to level (0 degrees)
    float tilt = (ROWS - 1 - row) * TILT_PER_ROW * DEG_PER_STEP;
    bool forward = (row % 2 == 0);

    for (int s = 0; s <= PAN_STEPS; s += READ_EVERY) {
      int panPos = forward ? s : PAN_STEPS - s;
      sendReading(panPos * DEG_PER_STEP, tilt);
      if (s < PAN_STEPS) {
        stepMotor(PAN_STEP_PIN, PAN_DIR_PIN, forward ? HIGH : LOW, READ_EVERY);
      }
    }

    if (row < ROWS - 1) {
      stepMotor(TILT_STEP_PIN, TILT_DIR_PIN, TILT_DOWN, TILT_PER_ROW);   // tilt DOWN a row
    }
  }

  // Tilt back UP to where it started
  stepMotor(TILT_STEP_PIN, TILT_DIR_PIN, !TILT_DOWN, TILT_PER_ROW * (ROWS - 1));
  Serial.println("done");
}

void loop() {
}
```
</details>

<details>
<summary>Python code (written by AI, based on our teacher's template)</summary>

```python
import serial
import serial.tools.list_ports
import matplotlib.pyplot as plt
from math import radians, sin, cos

# ===== HOW TO USE =====
# 1. Install the libraries once:  pip3 install pyserial matplotlib
# 2. Upload the scanner code to the Arduino, then QUIT the Arduino IDE
#    (if it's open, Python can't connect: "Resource busy").
# 3. Run:  python3 scanner3d_team.py
#
# The script tries to find the Arduino's port on its own.
# If it picks the wrong one, type your port between the quotes below.
# Find it in the Arduino IDE under Tools -> Port.
# Mac example: '/dev/cu.usbserial-130'   Windows example: 'COM3'
port = ''
baudrate = 9600   # must match Serial.begin() in the Arduino code

# Auto-find the Arduino port if none was typed in
if port == '':
    for p in serial.tools.list_ports.comports():
        name = (p.device + ' ' + str(p.description)).lower()
        if 'usb' in name or 'arduino' in name or 'ch340' in name:
            port = p.device
            break

if port == '':
    print('!!! Could not find the Arduino. Plug it in, or type the port into the script. !!!')
    exit()

print('Using port:', port)
ser = serial.Serial(port, baudrate, timeout=None)

# Lists to store the 3D points
x_coords = []
y_coords = []
z_coords = []

# Set up a live 3D plot
plt.ion()
plot_fig = plt.figure()
plot_axes = plot_fig.add_subplot(projection='3d')


def redraw():
    plot_axes.cla()
    plot_axes.scatter(x_coords, y_coords, z_coords, c=z_coords, cmap='viridis', s=8)
    plot_axes.set_xlabel('X (cm)')
    plot_axes.set_ylabel('Y (cm)')
    plot_axes.set_zlabel('Z (cm)')
    plt.pause(0.01)


# Opening the port restarts the Uno, so the scan begins on its own.
# Read lines until we receive the word 'start'
print('Waiting for the Arduino to start...')
while True:
    data_str = ser.readline().decode(errors='ignore')
    if 'start' in data_str:
        break
print('Scanning!')

count = 0
while True:
    data_str = ser.readline().decode(errors='ignore').strip()

    # If this line contains 'done', the scan is finished
    if 'done' in data_str:
        break

    # Each line looks like 'pan,tilt,distance', for example '36.0,9.0,24.50'
    try:
        pan_str, tilt_str, dist_str = data_str.split(',')
        pan = float(pan_str)
        tilt = float(tilt_str)
        dist = float(dist_str)
    except ValueError:
        print('Skipped a bad line:', data_str)
        continue

    # -1 means the sensor saw nothing in range, so skip it
    if dist < 0:
        continue

    # Convert from angles + distance to X, Y, Z
    # (trig functions need radians, not degrees)
    p = radians(pan)
    t = radians(tilt)
    x = dist * cos(t) * cos(p)
    y = dist * cos(t) * sin(p)
    z = dist * sin(t)

    print(f'Pan: {pan}  Tilt: {tilt}  Dist: {dist:.1f}  ->  X: {x:.1f}  Y: {y:.1f}  Z: {z:.1f}')

    x_coords.append(x)
    y_coords.append(y)
    z_coords.append(z)

    # Update the plot every 20 points (updating every point is slow)
    count += 1
    if count % 20 == 0:
        redraw()

ser.close()
print(f'Done! Got {len(x_coords)} points.')

# Show the final plot and keep the window open
if x_coords:
    redraw()
plt.ioff()
plt.show()
```
</details>

## Resources + AI use
- Our teacher's template Arduino and Python code
- [Pololu A4988 driver page](https://www.pololu.com/product/1182)
- [Adafruit IR distance sensor (product 164)](https://www.adafruit.com/products/164)
- AI: Claude (made by Anthropic)

I used AI to write the code, and it was really helpful but also really frustrating at the same time, since it kept getting the code wrong and not allowing the top motor to spin properly.

## Groupwork discussion
Dylan and Cecilia were in my group. Cecilia was in charge of managing the wires, grabbing the equipment, and grabbing the parts, while Dylan was in charge of the Python code. I was in charge of building it and doing the Arduino code.

## Classroom community
No one from outside my group helped me, other than AI for writing my Arduino and Python code and changing up the Python code. A classmate used a resistor on 12V, which caused the resistor to blow up.
