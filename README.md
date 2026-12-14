```python
#include "BluetoothSerial.h"

BluetoothSerial SerialBT;
const int LED = 2;

void setup() {
  Serial.begin(115200);
  pinMode(LED, OUTPUT);
  digitalWrite(LED, LOW);
  SerialBT.begin("ESP32_SOS");
  Serial.println("Bluetooth готов. Ожидание...");
}

void loop() {
  if (SerialBT.hasClient()) {
    playSOS();
  } else {
    digitalWrite(LED, LOW);
  }
}

void playSOS() {
  dot();
  dot();
  dot();
  delay(400);

  tire();
  tire();
  tire();
  delay(400);

  dot();
  dot();
  dot();
  delay(1000);
}

void dot() {
  if (!SerialBT.hasClient()) return;
  digitalWrite(LED, HIGH);
  delay(200);
  digitalWrite(LED, LOW);
  delay(200);
}

void tire() {
  if (!SerialBT.hasClient()) return;
  digitalWrite(LED, HIGH);
  delay(600);
  digitalWrite(LED, LOW);
  delay(200);
}
```
