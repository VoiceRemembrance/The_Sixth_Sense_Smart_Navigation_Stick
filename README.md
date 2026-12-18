# The Sixth Sense :  Smart Navigation Stick for Visually Impaired Persons

An Arduino UNO-based assistive prototype that detects nearby obstacles
using an ultrasonic sensor and alerts the user through an audible
buzzer.

![Project overview](images/project-overview.jpg)

> Replace the image path above with a photograph of the completed
> prototype. Add project photographs to the `images/` folder.

## Problem Statement

Visually impaired people may encounter obstacles while walking. A
conventional white cane helps users identify obstacles through physical
contact, but it may not provide an electronic warning before the user
reaches an object.

This project explores a low-cost electronic aid that measures the
distance to objects in front of the stick and provides an audible
warning when an object is within a configurable distance.

## Objective

To develop a simple, portable prototype that detects objects in front of
the stick without requiring physical contact, measures approximate
distance, and activates an audible warning when the measured distance
reaches a preset threshold.

## Features

-   Ultrasonic distance measurement.
-   Configurable obstacle-warning threshold (currently 100 cm).
-   Audible warning through a buzzer.
-   Repeated measurements while powered.
-   Serial Monitor output for testing and debugging.
-   Low-cost, beginner-friendly hardware architecture.

## How It Works --- Overview

The ultrasonic sensor sends a short burst of sound waves and detects the
returning echo. The Arduino measures the echo pulse duration and
estimates the distance to the reflecting object. It compares that
distance with the threshold defined in the program. If the distance is
at or below the threshold, the buzzer is activated; otherwise, the
buzzer is switched off.

See
[WORKING_MODEL_COMPONENTS_WIRING.md](WORKING_MODEL_COMPONENTS_WIRING.md)
for the detailed working model, component list and wiring instructions.

## Software

The controller is programmed using the Arduino IDE. The source code is
available in
[Smart_Navigation_Stick.ino.md](Smart_Navigation_Stick.ino.md).

### Uploading the program

1.  Install and open Arduino IDE.
2.  Connect the Arduino UNO to the computer using a USB cable.
3.  Create a new Arduino IDE sketch and copy the code from
    `Smart_Navigation_Stick.ino.md` (inside its code block).
4.  Select **Arduino UNO** as the board and select the correct serial
    port.
5.  Verify and upload the program.
6.  Open Serial Monitor at **9600 baud** to view distance readings and
    status messages.

## Testing and Demonstration

1.  Power the Arduino.
2.  Open Serial Monitor at 9600 baud if distance readings are required.
3.  Place a suitable flat object in front of the ultrasonic sensor.
4.  Move the object towards and away from the sensor.
5.  Observe the measured distance and buzzer response.

The current program uses a 100 cm threshold. Actual detection depends on
the target's size, surface, angle and environment.

## Limitations and Safety

This is an educational prototype, not a certified mobility aid. It must
not be relied upon as the sole means of navigation or personal safety.

Current limitations: - A single forward-facing sensor provides limited
detection coverage. - The prototype does not identify object types. - It
does not reliably detect stairs, drop-offs or holes. - It does not
provide left/right directional guidance. - Ultrasonic readings can be
unreliable for soft, narrow, angled or irregular surfaces. - If no echo
is received, the current program switches the buzzer off. A missing echo
does not prove that the path is clear.

Users should continue to use established mobility aids and appropriate
orientation and mobility techniques. Test the prototype in a controlled
environment.

## Future Scope

Possible improvements include: - Additional sensors for wider or
multi-directional coverage. - Vibration feedback with different patterns
for different directions. - Distance-dependent beep patterns instead of
a continuous buzzer. - Downward-facing sensing to investigate certain
ground-level hazards. - GPS and a phone-based emergency-location
feature. - Bluetooth connectivity and a mobile application. -
Camera-based object recognition and voice feedback. - Improved
enclosure, mounting, weather resistance and battery monitoring.

These are proposed future enhancements; they are not implemented in the
current prototype.

## Repository Structure

``` text
smart-navigation-stick/
├── README.md
├── WORKING_MODEL_COMPONENTS_WIRING.md
├── Smart_Navigation_Stick.ino.md
└── images/
    ├── project-overview.jpg
    ├── circuit-diagram.png
    └── final-prototype.jpg
```

Add your own photographs and circuit diagram to the `images/` folder,
then update the image paths in this document.

## Project Demonstration

Add your demonstration video link here:

[Watch the project demonstration](https://www.youtube.com/)

Replace the link above with the actual video URL when available.

## Acknowledgements

This project was developed as an educational hardware prototype using
Arduino-based embedded systems and ultrasonic sensing.

## Disclaimer

This project is intended for learning and demonstration. It has not been
clinically evaluated, certified or validated as a safe navigation
device. Do not use it as a replacement for a white cane, guide dog,
mobility training or other established assistive support.
