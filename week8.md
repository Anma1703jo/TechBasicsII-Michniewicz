##### Week 8

Hey there! Since we didn't do much on our own this week, I just wanted to share my Code for the last exercise. 
I didn't film it, but it blinked, i swear

```css
const int LED = 13;

void setup() {
  pinMode(LED, OUTPUT);
}

void loop() {
  if (Serial.available() > 0) {
    String command = Serial.readStringUntil("\n");
    command.trim();
  }

  if (String command = "BLINK") {
    digitalWrite(LED, HIGH);
    delay(1000);
    digitalWrite(LED, LOW);
    delay(500);
    digitalWrite(LED, HIGH);
    delay(1000);
    digitalWrite(LED, LOW);
    delay(2000);
  }
} ```

