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

#output

<img width="1903" height="891" alt="Image" src="https://github.com/user-attachments/assets/3abc8cb6-e6e6-4ef0-ac43-912af20c7927" />
<img width="1877" height="876" alt="Image" src="https://github.com/user-attachments/assets/4212c5f7-1520-4842-a9d7-c4443ced8ed8" />
<img width="1898" height="888" alt="Image" src="https://github.com/user-attachments/assets/b38f51f9-9b8c-439c-98cc-f1e2abb61937" />
<img width="1898" height="901" alt="Image" src="https://github.com/user-attachments/assets/6757f4bc-b79d-44af-b276-0ce6fcb3ea0d" />
