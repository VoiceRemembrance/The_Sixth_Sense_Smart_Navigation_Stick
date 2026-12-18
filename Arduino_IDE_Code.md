# Arduino Source Code --- Smart Navigation Stick

This file contains the Arduino UNO program for the current prototype.

## Arduino code

``` cpp
// SMART BLIND STICK
// Arduino UNO + HC-SR04 + Active Buzzer

// Pin definitions
const int trigPin = 2;
const int echoPin = 4;
const int buzzerPin = 8;

// Obstacle detection threshold in centimetres
const int detectionDistance = 100;

float distance;
unsigned long duration;

void setup() {

  // Configure sensor pins
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  // Configure buzzer
  pinMode(buzzerPin, OUTPUT);

  // Initially keep buzzer OFF
  digitalWrite(buzzerPin, LOW);

  // Start Serial Monitor
  Serial.begin(9600);

  Serial.println("Smart Blind Stick Started");
}

void loop() {

  // Ensure trigger starts LOW
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  // Send ultrasonic pulse
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // Measure echo response (timeout: 30 milliseconds)
  duration = pulseIn(echoPin, HIGH, 30000UL);

  // Calculate distance
  if (duration == 0) {

    // No echo received
    distance = -1;

    // Keep buzzer OFF if no valid reading
    digitalWrite(buzzerPin, LOW);

    Serial.println("No obstacle detected / No echo");

  } else {

    distance = (duration * 0.0343) / 2.0;

    Serial.print("Distance: ");
    Serial.print(distance);
    Serial.println(" cm");

    // Check whether an obstacle is nearby
    if (distance <= detectionDistance) {

      digitalWrite(buzzerPin, HIGH);

      Serial.println("WARNING! Obstacle detected.");

    } else {

      digitalWrite(buzzerPin, LOW);

      Serial.println("Path clear.");

    }
  }

  // Small delay before next measurement
  delay(100);
}
```

## Upload instructions

1.  Open Arduino IDE.
2.  Create a new sketch.
3.  Copy the code above into the sketch.
4.  Select **Arduino UNO** as the board.
5.  Select the correct serial port.
6.  Click **Verify**, then **Upload**.
7.  Open Serial Monitor and select **9600 baud**.

## Adjusting the detection threshold

The current threshold is 100 cm:

``` cpp
const int detectionDistance = 100;
```

Change `100` to another distance in centimetres if required. For
example, `150` sets the buzzer activation threshold to 150 cm.


