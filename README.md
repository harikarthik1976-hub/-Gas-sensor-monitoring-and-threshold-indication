# -Gas-sensor-monitoring-and-threshold-indication

Name: HARI KARTHIK S

Reg No: 212224080017

## Aim 

To acquire the analog output of an MQ-series gas sensor and create a threshold
based alarm. 

## Learning Objectives 

• Read an analog sensor voltage. 

• Understand that MQ modules require warm-up and calibration 
considerations. 

• Implement threshold logic. 

## Required Components / Software 
• Arduino Uno/ESP32 
• MQ-2 or MQ-135 module 
• LED 
• Buzzer 

## Theory 
MQ-series modules are useful for relative gas/smoke demonstrations. They 
should not be presented as calibrated laboratory gas analyzers without suitable 
calibration and controlled test conditions. In the lab, use the analog output to learn 
thresholding, trend monitoring and alarm handling. 

## Procedure 

1) Power the module and allow its required warm-up. 

2) Read the analog value repeatedly. 

3) Select a threshold from observed baseline data; do not assume a 
universal PPM calibration. 

4) Trigger LED/buzzer when the measured value exceeds the threshold. 

5) Record clean-air baseline and test values. 

## Program / Logic 

#define MQ135_PIN A0
#define LED_PIN 7
#define BUZZER_PIN 8

int gasValue;
int threshold = 400;

void setup() {
  Serial.begin(9600);

  pinMode(LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  digitalWrite(LED_PIN, LOW);
  digitalWrite(BUZZER_PIN, LOW);

  Serial.println("MQ135 Gas Monitoring System");
}

void loop() {

  gasValue = analogRead(MQ135_PIN);

  Serial.print("Gas Sensor Value: ");
  Serial.println(gasValue);

  if (gasValue > threshold) {

  digitalWrite(LED_PIN, HIGH);
  digitalWrite(BUZZER_PIN, HIGH);

  Serial.println("WARNING: GAS LEVEL HIGH!");
  Serial.println("LED: ON | BUZZER: ON");

  }
  else {

  digitalWrite(LED_PIN, LOW);
  digitalWrite(BUZZER_PIN, LOW);

  Serial.println("NORMAL BASELINE");
  Serial.println("LED: OFF | BUZZER: OFF");

  }

  Serial.println("----------------------");
  delay(1000);
}


## Expected Output 

Normal baseline -> alarm OFF. 
Above threshold -> LED and buzzer ON. 

## Output

<img width="1920" height="1080" alt="Screenshot (136)" src="https://github.com/user-attachments/assets/e3dce3e2-5c42-42a4-88a3-4cfc278ab5c7" />


## Result 

The sensor analog signal is acquired and a threshold alarm is implemented. 

## Viva Questions 

• Why is warm-up important? 

• Why should the threshold be experimentally selected? 

• Is the raw MQ reading equal to gas concentration in ppm? 

• How would you filter a noisy reading? 

## Troubleshooting 

• Unstable readings: allow warm-up and average samples.

• ESP32 ADC saturates: verify analog range and board-safe voltage. 

• False alarm: use moving average/hysteresis instead of a single threshold. 

## Extension Activity 

Add moving-average filtering and two thresholds (alarm ON and alarm OFF) 
to create hysteresis. 
