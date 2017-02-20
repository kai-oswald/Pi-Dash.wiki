Einfaches Skript, das bisher nur einmal sendet! Erweiterungen können dann eingefügt werden, sobald das Steckbrett da ist: 
```
#include <ESP8266WiFi.h>
#define SSID "wlantest"
#define PASSWORD "testwlan"

void setup() {
  Serial.begin(115200);
  Serial.println();

  WiFi.begin(SSID, PASSWORD);

  Serial.print("Connecting");
  while (WiFi.status() != WL_CONNECTED)
  {
    delay(500);
    Serial.print(".");
  }
  Serial.println();

  Serial.print("Connected, IP address: ");
  Serial.println(WiFi.localIP());

  WiFiClient tcpClient;
  if (tcpClient.connect("192.168.1.1", 5005)) {
    const unsigned char data[] = "1";
    tcpClient.write(data, sizeof(data));
    Serial.print("Sent!");
    delay(1000);
    String line;
    while(tcpClient.available()){
      line = tcpClient.readStringUntil('\r');
    }
    if(line=="200"){
      Serial.print("Erfolgreich!");
      //Do Something that shows that it was successfully
    }else{
      //Do Something that shows that it was NOT successfully!
    }
  }

}
void loop() {

}

```