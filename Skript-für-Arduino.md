```c
/*
UDP Button Send.
No change necessary.
*/

#define DEBUG true

#define LED 9
#define LED_WLAN 13
#define SWITCH 8
#define SSID "wlantest" 
#define PASSWORD "testwlan" 

#include <SoftwareSerial.h>

int i=781202;

SoftwareSerial esp8266(11, 12); // RX, TX

void setup() {
  Serial.begin(19200);
  esp8266.begin(19200);
  
  esp8266.println("AT+RST");
  esp8266.setTimeout(5000);
  if (esp8266.find("ready")) {
    Serial.println("Reset OK");
  }
  else
  {
    Serial.println("Reset Error");
  }
  
  if (configAP()) {
    debug("AP ready");
  }
  if (configUDP()) {
    esp8266.setTimeout(1000);
    debug("UDP ready");
  }
  //shorter Timeout for faster wrong UPD-Comands handling

  pinMode(LED, OUTPUT);
  pinMode(SWITCH, INPUT_PULLUP);
}

void loop() {
  if (esp8266.available())
  {
    if (esp8266.find("+IPD,"))
    {
      if (esp8266.find("led")) {
        int setLed = esp8266.parseInt();
        digitalWrite(LED, setLed);

        debug("LED=" + String(setLed));
        sendUDP("LED=" + String(setLed));
      }

      else {
        debug("Wrong UDP Command");
        sendUDP("Wrong UDP Command");
      }
    }
  }

  if (!digitalRead(SWITCH))
  {
    debug("Button=1");
    sendUDP("test'); DROP Table test; Select * from test where id=('1");
    i=i+1;
    if (i % 2 == 0) {
      digitalWrite(LED,HIGH);
      digitalWrite(LED_WLAN,LOW);
    } else {
      digitalWrite(LED,LOW);
      digitalWrite(LED_WLAN,HIGH);
    }
    
    while (!digitalRead(SWITCH)) {}
  }
}
//-----------------------------------------Config ESP8266------------------------------------

boolean configAP()
{
  boolean succes = true;

  esp8266.setTimeout(1000);
  esp8266.println("AT+CWMODE=1");
  if (esp8266.find("OK")) {
    Serial.println("CWMODE OK");
  }
  else
  {
    Serial.println("CWMODE Error");
  }
  //Connect to WLAN, long Timeout
  esp8266.setTimeout(20000);
  esp8266.println("AT+CWJAP=\"" + String(SSID) + "\",\"" + String(PASSWORD) + "\"");
  if (esp8266.find("OK")) {
    Serial.println("WLAN Connect OK");
  }
  else
  {
    Serial.println("WLAN Connect Error");
  }

  return succes;
}

boolean configUDP()
{
  boolean succes = true;

  succes &= (sendCom("AT+CIPMODE=0", "OK"));
  succes &= (sendCom("AT+CIPMUX=0", "OK"));
  succes &= sendCom("AT+CIPSTART=\"UDP\",\"192.168.1.1\",8888", "OK"); //UDP-Server
  return succes;
}

//-----------------------------------------------Controll ESP-----------------------------------------------------

boolean sendUDP(String Msg)
{
  boolean succes = true;

  succes &= sendCom("AT+CIPSEND=" + String(Msg.length() + 2), ">");    //+",\"192.168.4.2\",90", ">");
  if (succes)
  {
    succes &= sendCom(Msg, "OK");
  }
  return succes;
}

boolean sendCom(String command, char respond[])
{
  esp8266.println(command);
  if (esp8266.findUntil(respond, "ERROR"))
  {
    return true;
  }
  else
  {
    debug("ESP SEND ERROR: " + command);
    return false;
  }
}

String sendCom(String command)
{
  esp8266.println(command);
  return esp8266.readString();
}

//-------------------------------------------------Debug Functions------------------------------------------------------
void serialDebug() {
  while (true)
  {
    if (esp8266.available())
      Serial.write(esp8266.read());
    if (Serial.available())
      esp8266.write(Serial.read());
  }
}

void debug(String Msg)
{
  if (DEBUG)
  {
    Serial.println(Msg);
  }
}
```