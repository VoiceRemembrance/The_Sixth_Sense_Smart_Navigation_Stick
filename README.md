# The Sixth Sense — Smart Navigation Stick

An Arduino UNO-based assistive prototype that uses an ultrasonic sensor to detect nearby obstacles and alerts the user with a buzzer.

## How It Works

The HC-SR04 ultrasonic sensor sends sound waves and detects their returning echo. The Arduino calculates the approximate distance and compares it with the programmed threshold. When an obstacle is detected within **100 cm**, the buzzer turns on; otherwise, it remains off.

## Components

- Arduino UNO
- HC-SR04 ultrasonic sensor
- Active buzzer
- 9V battery and battery clip
- Male to Female Jumper wires
- Walking stick 

## Software

The Arduino program is provided in [`Arduino_IDE_Code.md`](Arduino_IDE_Code.md).

1. Open the code file and copy the sketch into the Arduino IDE.
2. Connect the Arduino UNO to a computer using a USB cable.
3. Select **Arduino UNO** and the correct port.
4. Verify and upload the sketch.
5. Disconnect the USB cable and power the prototype using the 9V battery.

## Working Model and Wiring

See [`Working_Model.md`](Working_Model.md) for the detailed working principle, component list, pin connections, testing steps and important safety information.

## Cost

The estimated cost of developing our Smart Navigation Stick prototype is approximately ₹750, making it a cost-effective alternative to commercially available smart navigation sticks, which typically range from ₹3,000 to ₹15,000. Our project aims to demonstrate the basic functionality of ultrasonic obstacle detection and audible alerts at a significantly lower cost, making the concept more affordable, accessible and can be assembled easily.

## Limitations and Safety

This is an educational prototype, not a certified mobility aid. It has not been clinically evaluated or certified for safe navigation. Its single forward-facing sensor has limited coverage and does not reliably detect stairs, holes or drop-offs, identify objects, or provide directional guidance. A missing ultrasonic echo does not mean the path is clear.

## Future Scope

Possible improvements include additional sensors, vibration alerts, directional guidance, GPS/mobile connectivity and camera-based object recognition. These features are **not implemented** in the current prototype.

## Project Photos

For project photographs, please refer to the `images/` folder in this repository. To keep the README concise and uncluttered, the photographs are provided separately rather than displayed here.
