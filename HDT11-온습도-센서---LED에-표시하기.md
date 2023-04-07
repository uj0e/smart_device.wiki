# HDT11 온습도 센서 ->LED에 표시하기

## 

led display 및 dht11을 활용하는 실습을 진행하였다.<br>


## 코드

```
// #include <LiquidCrystal_I2C.h>

// int lcdColumns = 16;
// int lcdRows = 2;

// LiquidCrystal_I2C lcd (0x27, lcdColumns, lcdRows); // 0x27 or 0x3F

// void setup () {
// lcd.init ();
// lcd.backlight ();
// }


// void loop () {
// lcd.setCursor (0, 0);
// lcd.print ( "Hello, World!");
// delay(1000);
// lcd.clear ();
// lcd.setCursor (0,1);
// lcd.print ( "Hello, World!");
// delay(1000);
// lcd.clear ();
// }

// void setup()
// {
//   Wire.begin();

//   Serial.begin(9600);
//   while (!Serial);             // Leonardo: wait for serial monitor
//   Serial.println("\nI2C Scanner");
// }


// void loop()
// {
//   byte error, address;
//   int nDevices;

//   Serial.println("Scanning...");

//   nDevices = 0;
//   for(address = 1; address < 127; address++ ) 
//   {
//     // The i2c_scanner uses the return value of
//     // the Write.endTransmisstion to see if
//     // a device did acknowledge to the address.
//     Wire.beginTransmission(address);
//     error = Wire.endTransmission();

//     if (error == 0)
//     {
//       Serial.print("I2C device found at address 0x");
//       if (address<16) 
//         Serial.print("0");
//       Serial.print(address,HEX);
//       Serial.println("  !");

//       nDevices++;
//     }
//     else if (error==4) 
//     {
//       Serial.print("Unknown error at address 0x");
//       if (address<16) 
//         Serial.print("0");
//       Serial.println(address,HEX);
//     }    
//   }
//   if (nDevices == 0)
//     Serial.println("No I2C devices found\n");
//   else
//     Serial.println("done\n");

//   delay(5000);           // wait 5 seconds for next scan
// }

#include "DHT.h"
#include <LiquidCrystal_I2C.h>

#define DHT11_PIN 13
int lcdColumns = 16;
int lcdRows = 2;
DHT dht(DHT11_PIN, DHT11);
float hum; //Stores humidity value
float temp; //Stores temperature value
LiquidCrystal_I2C lcd(0x27, lcdColumns, lcdRows);


void setup() {

lcd.init();
lcd.backlight();
}

void loop() {
hum = dht.readHumidity();
temp = dht.readTemperature();
Serial.println(dht.readHumidity());

lcd.setCursor(0, 0);
lcd.print("Humidity: ");
lcd.print(hum);
delay(1000);
lcd.setCursor(0,1);
lcd.print("Temp: ");
lcd.print(temp);
delay(1000);
lcd.clear();
Serial.print("Humidity: ");
Serial.print(hum);
Serial.print(" %, Temp: ");
Serial.print(temp);
Serial.println(" Celsius");
delay(200); //Delay 2 sec.
}
```
## 결과
<img src = "https://user-images.githubusercontent.com/50102517/229045540-695b1ed9-d1d3-4f92-a532-8706130ba4a4.png" />
<img src = "https://user-images.githubusercontent.com/50102517/229045566-81da7e1c-c8e7-4a28-840d-8c59331500da.gif" width = 500 height = 800 />
<img src = "https://user-images.githubusercontent.com/50102517/229045932-facbf573-773c-4653-a8fd-978d9f02c0ce.gif" width = 500 height = 800 />
