# ESP32 - ThingSpeak를 활용한 WiFi 연결
<br>
<br>

## 코드
```
#include <ThingSpeak.h>
#include <WiFi.h>
const char* ssid = "";
const char* password = "";
WiFiClient client;
unsigned long ch1_ID = ;
const char* ch1_WriteKey = "";
void setup() {
  Serial.begin(115200);
  delay(10);
  initWiFi();
  ThingSpeak.begin(client);
}
void loop() {
  int i;
  for (i = 0; i < 4; ++i)
  {
  ThingSpeak.writeField(ch1_ID, 1, i, ch1_WriteKey);
  delay(15000);
  }
}
void initWiFi() {
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.println(".");
  }
}
```
<br>
<br>

## API Keys
<img src = "https://user-images.githubusercontent.com/50102517/235074907-26442b43-89d4-45b3-a90b-62667c994db4.PNG" />

<br>
<br>

## 결과
<img src = "https://user-images.githubusercontent.com/50102517/235075101-01e3fef1-dd0d-40f0-8871-fa04a60011ff.PNG" />


