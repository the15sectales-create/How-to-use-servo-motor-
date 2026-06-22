#include <Servo.h>

Servo myServo;  // Create servo object

void setup() {
  myServo.attach(9);  // Attaches the servo on pin 9
}

void loop() {
  myServo.write(0);     // Turn to 0 degrees
  delay(1000);          // Wait 1 second for it to get there

  myServo.write(90);    // Turn to 90 degrees
  delay(1000);          // Wait 1 second

  myServo.write(180);   // Turn to 180 degrees
  delay(1000);          // Wait 1 second
}
