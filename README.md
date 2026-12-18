# The Sixth Sense — Smart Navigation Stick

An Arduino UNO-based assistive prototype that uses an ultrasonic sensor to detect nearby obstacles and alerts the user with a buzzer.

## Project Photos

![Project photo 1](images/Image%201.jpeg)
![Project photo 2](images/Image%202.jpeg)
![Project photo 3](images/Image%203.jpeg)
![Project photo 4](images/Image%204.jpeg)
![Project photo 5](images/Image%205.jpeg)

## How It Works

The HC-SR04 ultrasonic sensor sends sound waves and detects their returning echo. The Arduino calculates the approximate distance and compares it with the programmed threshold. When an obstacle is detected within **100 cm**, the buzzer turns on; otherwise, it remains off.

## Components

- Arduino UNO
- HC-SR04 ultrasonic sensor
- Active buzzer
- 9V battery and battery clip
- Jumper wires
- Walking stick or support structure

## Software

The Arduino program is provided in [`Arduino IDE Code.md`](Arduino%20IDE%20Code.md).

1. Open the code file and copy the sketch into the Arduino IDE.
2. Connect the Arduino UNO to a computer using a USB cable.
3. Select **Arduino UNO** and the correct port.
4. Verify and upload the sketch.
5. Disconnect the USB cable and power the prototype using the 9V battery.

## Working Model and Wiring

See [`Working_Model.md`](Working_Model.md) for the detailed working principle, component list, pin connections, testing steps and important safety information.

## Limitations and Safety

This is an educational prototype, not a certified mobility aid. Its single forward-facing sensor has limited coverage and does not reliably detect stairs, holes or drop-offs, identify objects, or provide directional guidance. A missing ultrasonic echo does not mean the path is clear.

Use and test the prototype only in a controlled environment. It must not replace a white cane, guide dog or established mobility techniques.

## Future Scope

Possible improvements include additional sensors, vibration alerts, directional guidance, GPS/mobile connectivity and camera-based object recognition. These features are **not implemented** in the current prototype.

## Demonstration

Add the project demonstration video link here when available.

## Disclaimer

This project is intended for educational and demonstration purposes only. It has not been clinically evaluated or certified for safe navigation.
