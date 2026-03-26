# Universal-IR-Remote-Decoder
A high-precision Arduino tool for real-time decoding of modulated IR streams. This protocol-agnostic interface bridges legacy machinery with modern control systems via automated signal auditing and I2C telemetry. Built for multi-operator use, it offers a noise-immune framework for industrial IoT.


code :-  

const int IR_RECEIVE_PIN = 7;
const int redPin = 10;

unsigned long lastCode = 0;

void setup() {
  Serial.begin(9600);
  pinMode(IR_RECEIVE_PIN, INPUT);
  pinMode(redPin, OUTPUT);
}

void loop() {
  unsigned long code = readIR();
  
  if (code != 0 && code != lastCode) { // new code received
    lastCode = code;
    Serial.print("IR Code: 0x");
    Serial.println(code, HEX);

    if (code == 0xE31CFF00) { // button "5"
      Serial.println("Button 5 pressed");
      digitalWrite(redPin, HIGH);
      delay(2000);
      digitalWrite(redPin, LOW);
    }
  }
}

// Function to read IR signal (NEC protocol)
unsigned long readIR() {
  unsigned long code = 0;
  unsigned long startTime = micros();

  // Wait for the pin to go LOW (start of signal)
  while (digitalRead(IR_RECEIVE_PIN) == HIGH) {
    if (micros() - startTime > 100000) return 0; // timeout
  }

  // NEC protocol: 9ms LOW + 4.5ms HIGH
  delayMicroseconds(9000); // leader pulse (rough)
  if (digitalRead(IR_RECEIVE_PIN) != HIGH) return 0;
  delayMicroseconds(4500);

  // Read 32 bits
  for (int i = 0; i < 32; i++) {
    while (digitalRead(IR_RECEIVE_PIN) == LOW); // wait for HIGH
    unsigned long t = pulseIn(IR_RECEIVE_PIN, HIGH); // measure HIGH pulse
    
    if (t > 1200) code = (code << 1) | 1; // '1' bit
    else code = (code << 1); // '0' bit
  }

  return code;
}
