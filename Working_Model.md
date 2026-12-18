# Working Model, Components and Wiring

This document describes the current Smart Navigation Stick prototype
built using an Arduino UNO, an HC-SR04 ultrasonic sensor and an active
buzzer.

## 1. Working Model

The prototype uses ultrasonic time-of-flight measurement to estimate the
distance to an object in front of the sensor.

### Working sequence

1.  The Arduino sets the sensor's TRIG pin LOW briefly.
2.  The Arduino sends a 10-microsecond HIGH pulse to TRIG.
3.  The HC-SR04 emits an ultrasonic burst.
4.  The sound reflects from an object and returns to the sensor.
5.  The sensor produces an ECHO pulse whose HIGH duration represents the
    round-trip travel time.
6.  The Arduino measures that duration using `pulseIn()`.
7.  The program calculates the approximate one-way distance.
8.  If the measured distance is less than or equal to the configured
    threshold, the buzzer turns ON. Otherwise, it turns OFF.

### Distance formula

``` text
Distance (cm) = Echo duration (microseconds) × 0.0343 / 2
```

The approximate speed of sound used by the program is 0.0343 cm per
microsecond. Division by two is required because the sound travels to
the object and back.

### Current threshold

``` cpp
const int detectionDistance = 100;
```

The buzzer is activated when a valid measured distance is 100 cm or
less. This is a software threshold, not the maximum range of the sensor.

## 2. Components

  --------------------------------------------------------------------------
                   No. Component                    Quantity Purpose
  -------------------- ---------------- -------------------- ---------------
                     1 Arduino UNO                         1 Reads the
                       (5V-compatible                        sensor,
                       board)                                calculates
                                                             distance and
                                                             controls the
                                                             buzzer

                     2 HC-SR04                             1 Measures
                       ultrasonic                            distance to
                       sensor                                objects in
                                                             front of the
                                                             stick

                     3 5V active buzzer                    1 Provides an
                                                             audible warning

                     4 9V battery                          1 Portable power
                                                             source for a
                                                             short
                                                             demonstration

                     5 9V battery                          1 Connects the
                       snap/clip                             battery to the
                                                             Arduino power
                                                             input

                     6 Male-to-female            As required Makes
                       jumper wires                          electrical
                                                             connections

                     7 Walking stick or                    1 Holds the
                       suitable support                      prototype
                                                             components

                     8 Insulation tape           As required Secures and
                       / mounting                            insulates the
                       material                              prototype
  --------------------------------------------------------------------------

**Buzzer note:** Direct connection to an Arduino digital pin is
appropriate only if the buzzer's current requirement is within the
board's safe output limits. Check the buzzer datasheet or label. If it
requires more current, use a transistor driver.

## 3. Pin-by-Pin Wiring

### A. HC-SR04 ultrasonic sensor to Arduino UNO

  HC-SR04 pin   Arduino UNO connection   Purpose
  ------------- ------------------------ ---------------------------------------
  VCC           5V                       Supplies power to the sensor
  GND           GND                      Common ground / return path
  TRIG          Digital pin 2            Arduino sends the trigger pulse
  ECHO          Digital pin 4            Arduino reads the echo pulse duration

### B. Active buzzer to Arduino UNO

  -----------------------------------------------------------------------
  Buzzer terminal         Arduino UNO connection  Purpose
  ----------------------- ----------------------- -----------------------
  Positive (+), red wire  Digital pin 8           Arduino controls buzzer
  if marked                                       activation

  Negative (-), black     GND                     Ground return
  wire if marked                                  
  -----------------------------------------------------------------------

Do not rely only on wire colour if the buzzer has polarity markings.
Follow the `+` and `-` markings or its datasheet.

### C. 9V battery to Arduino UNO

  Battery clip wire             Arduino UNO connection
  ----------------------------- ------------------------
  Positive (+), usually red     VIN
  Negative (-), usually black   GND

The Arduino UNO's GND pins are electrically common, so an available GND
pin may be used.

**Power precautions:** - Connect battery positive to VIN, not to the 5V
pin. - Connect battery negative to GND. - Check polarity before powering
the board. - Disconnect USB before attaching or changing battery
wiring. - Use a suitable regulated supply if a different battery
chemistry or voltage is used. - A rectangular 9V battery may have
limited runtime; it is suitable only for a short demonstration if it can
supply the required current. - Do not connect a battery with unknown
voltage or polarity.

## 4. Complete Connection Summary

  Component         Pin / wire     Arduino UNO pin
  ----------------- -------------- -----------------
  HC-SR04           VCC            5V
  HC-SR04           GND            GND
  HC-SR04           TRIG           D2
  HC-SR04           ECHO           D4
  Active buzzer     Positive (+)   D8
  Active buzzer     Negative (-)   GND
  9V battery clip   Positive (+)   VIN
  9V battery clip   Negative (-)   GND

## 5. Testing Procedure

1.  Inspect all connections and check for short circuits.
2.  Connect the Arduino to the computer by USB for programming and
    initial testing.
3.  Upload the Arduino program.
4.  Open Serial Monitor at 9600 baud.
5.  Place a flat object in front of the sensor.
6.  Move the object closer than 100 cm and observe whether the buzzer
    activates.
7.  Move the object beyond 100 cm and observe whether the buzzer
    switches off.
8.  For battery operation, disconnect USB and connect the correctly
    wired battery to VIN and GND.

## 6. Important Limitations

-   One sensor detects only within its effective field of view.
-   The HC-SR04's advertised maximum range is not guaranteed for every
    object or environment.
-   Soft, angled, narrow or irregular objects may produce weak or
    missing echoes.
-   A missing echo is not proof that the path is clear. The current
    program switches the buzzer off when no echo is received.
-   This prototype does not reliably detect stairs, holes, drop-offs or
    all head-level obstacles.
-   It does not provide directional guidance or object recognition.

This is an educational demonstration prototype, not a certified
replacement for a white cane or other established mobility aid.
