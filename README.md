# SPEECH-RECOGNITION-SYSTEM
String command = "";

void setup() {
  pinMode(8, OUTPUT);   //  LED 1
  pinMode(9, OUTPUT);   //  LED 2
  Serial.begin(9600);

  Serial.println("Speech Recognition System Simulation");
  Serial.println("Type commands:");
  Serial.println("LED 1 ON");
  Serial.println("LED 1 OFF");
  Serial.println("LED 2 ON");
  Serial.println("LED 2 OFF");
}

void loop() {
  if (Serial.available() > 0) {
    command = Serial.readStringUntil('\n');
    command.trim();
    command.toUpperCase();

    if (command == "LED 1 ON") {
      digitalWrite(8, HIGH);
      Serial.println("LED 1 Turned ON");
    }
    else if (command == "LED 1 OFF") {
      digitalWrite(8, LOW);
      Serial.println("LED 1 Turned OFF");
    }
    else if (command == "LED 2 ON") {
      digitalWrite(9, HIGH);
      Serial.println("LED 2 Turned ON");
    }
    else if (command == "LED 2 OFF") {
      digitalWrite(9, LOW);
      Serial.println("LED 2 Turned OFF");
    }
    else {
      Serial.println("Invalid Command");
    }
  }
}
