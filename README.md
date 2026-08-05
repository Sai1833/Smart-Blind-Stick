# 🦯 Smart Blind Stick

### Arduino-Powered Assistive Device for the Visually Impaired  
**Obstacle Detection + Wet Surface Alert | Real-Time Feedback**

<p align="center">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Microcontroller-Arduino%20UNO-00979D?style=for-the-badge&logo=arduino" />
  <img src="https://img.shields.io/badge/Sensors-Ultrasonic%20%2B%20Moisture-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Feedback-Vibration%20%2B%20Buzzer-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/College-SRKR%20Engineering%20College-red?style=for-the-badge" />
</p>

<p align="center">
  <img src="AI_Generated_img01.jpg" width="420" alt="Smart Blind Stick Concept"/>
</p>

---

## 🌟 Project Vision

Everyday navigation is a constant challenge for visually impaired individuals. Traditional white canes can only detect obstacles by physical contact and give no warning about wet or slippery floors.

**Smart Blind Stick** solves this by combining two sensors and two alert methods into a single, lightweight walking stick:

- **Ultrasonic sensor** detects obstacles up to **30 cm** ahead and triggers a **vibration motor**
- **Moisture sensor** detects wet surfaces and activates a **buzzer**

The result is a low-cost, easy-to-build, and highly practical assistive device that significantly improves safety and confidence while walking.

---

## ✨ Key Features

| Feature                        | Description                                      |
|--------------------------------|--------------------------------------------------|
| 📡 Obstacle Detection          | HC-SR04 Ultrasonic sensor (range < 30 cm)        |
| 💧 Wet Surface Detection       | YL-69 Moisture sensor                            |
| 📳 Haptic Feedback             | Vibration motor activates on obstacle             |
| 🔊 Audio Alert                 | Buzzer sounds when water is detected             |
| 🔋 Portable Power              | 9V battery operated                              |
| 💰 Low Cost & Easy to Build    | Common components + Arduino UNO                  |
| 🛠️ Fully Working Prototype     | Real hardware + Tinkercad simulation             |

---

## 🛠️ Hardware Stack

| Component                  | Purpose                              |
|---------------------------|--------------------------------------|
| Arduino UNO               | Main controller                      |
| HC-SR04 Ultrasonic Sensor | Distance / obstacle detection        |
| YL-69 Soil Moisture Sensor| Wet ground / water detection         |
| Vibration Motor           | Haptic alert for obstacles           |
| Buzzer                    | Audio alert for wet surfaces         |
| 220Ω Resistor + Transistor| Motor driver circuit                 |
| 9V Battery + Holder       | Power supply                         |
| Stick + Yellow Enclosure  | Physical structure & protection      |

---

## 🔄 How It Works


┌─────────────────────┐
│   SMART BLIND STICK │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Distance Measurement│  ← HC-SR04 Ultrasonic
└──────────┬──────────┘
           │
     ┌─────▼─────┐
     │ < 30 cm ? │
     └─────┬─────┘
        Yes│     No
           ▼      │
   Trigger Motor  │
           │      │
           └──────┤
                  ▼
        ┌─────────────────┐
        │ Water Detected? │  ← Moisture Sensor
        └────────┬────────┘
              Yes│     No
                 ▼
          Activate Buzzer


**Logic Summary**
- Distance < 30 cm → Vibration Motor ON  
- Moisture value > 600 → Buzzer ON  
- Both alerts can work independently and simultaneously

---

## 📸 Project Gallery

| Concept Design | Circuit Diagram | Final Prototype |
|----------------|-----------------|-----------------|
| ![Concept](AI_Generated_img01.jpg) | ![Circuit](Circuit_Diagram_img01.jpg) | ![Final 1](Final_Output_img01.jpg) |

| Real-world Testing | Flowchart | Simulation |
|--------------------|-----------|------------|
| ![Testing](Final_Output_img02.jpg) | ![Flow](Flow_chat_img_01.jpg) | ![Sim](Simulation_video_01.mp4) |

> Real hardware testing videos and Tinkercad simulation are included in the repository.

---

## 💻 Firmware Overview


// Pin Definitions
const int trigPin = 9;
const int echoPin = 10;
const int moisturePin = A0;
const int motorPin = 3;     // Vibration motor via transistor
const int buzzerPin = 5;

const int moistureThreshold = 600;

void setup() {
  Serial.begin(9600);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(motorPin, OUTPUT);
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  // Ultrasonic distance calculation
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH);
  int distance = duration * 0.034 / 2;

  // Obstacle → Vibration
  if (distance > 0 && distance < 30) {
    digitalWrite(motorPin, HIGH);
  } else {
    digitalWrite(motorPin, LOW);
  }

  // Wet surface → Buzzer
  int moistureValue = analogRead(moisturePin);
  if (moistureValue > moistureThreshold) {
    digitalWrite(buzzerPin, HIGH);
  } else {
    digitalWrite(buzzerPin, LOW);
  }

  delay(500);
}

Full source code is available in `Code.pdf`.

---

## 📁 Repository Structure


Smart-Blind-Stick/
├── AI_Generated_img01.jpg          # Concept render
├── Circuit_Diagram_img01.jpg       # Tinkercad circuit
├── Code.pdf                        # Complete Arduino code
├── Final_Output_img01.jpg          # Prototype photos
├── Final_Output_img02.jpg
├── Final_Output_img03.jpg
├── Final_Output_video_01.mp4       # Real testing video
├── Flow_chat_img_01.jpg            # System flowchart
├── Simulation_video_01.mp4         # Tinkercad simulation
├── Smart Blind Stick ppt.pptx      # Project presentation
├── Smart_Blind_Stick.dox           # Detailed project report
├── Smart_Blind_Stick.pdf           # Final report (PDF)
└── README.md


---

## 🚀 Future Enhancements

- [ ] GPS module for location tracking
- [ ] GSM / emergency SOS button
- [ ] Mobile app integration (Bluetooth)
- [ ] Solar charging + rechargeable battery
- [ ] AI-based obstacle classification (stairs, pits, moving objects)
- [ ] Different vibration patterns for different hazards
- [ ] Voice feedback using DFPlayer Mini

---

## 👨‍💻 Contributors

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/Sai1833">
        <img src="https://github.com/Sai1833.png" width="90px;" alt="Sai"/><br>
        <b>Sai Prakash</b>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/manohar0306-art">
        <img src="https://github.com/manohar0306-art.png" width="90px;" alt="Manohar"/><br>
        <b>Manohar</b>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Bhanu-79">
        <img src="https://github.com/Bhanu-79.png" width="90px;" alt="Bhanu"/><br>
        <b>Bhanu</b>
      </a>
    </td>
  </tr>
</table>

---

<p align="center">
  <b>Made with ❤️ to make the world a little safer for the visually impaired</b><br>
  <i>SRKR Engineering College • 2025</i>
</p>
