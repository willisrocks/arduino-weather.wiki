# Arduino-weather wiki!

## Week 9
MasterCode:

```
#include <SPI.h>
#include <Dhcp.h>
#include <Dns.h>
#include <HttpClient.h>
#include <Ethernet.h>
#include <EthernetClient.h>
#include <EthernetServer.h>
#include <EthernetUdp.h>
#include <SD.h>
#include <Wire.h>
#include <Adafruit_MPL3115A2.h>

Adafruit_MPL3115A2 baro = Adafruit_MPL3115A2();

byte mac[] = { 0xFE, 0xAD, 0xBE, 0xEF, 0xFE, 0xDE };
const char kHostname[] = "httpbin.org";
// Path to download (this is the bit after the hostname in the URL
// that you want to download

const char kPath[] = "/post?ross=noob";
// Number of milliseconds to wait without receiving any data before we give up

const int kNetworkTimeout = 30 * 1000;
// Number of milliseconds to wait if no data is available before trying again

const int kNetworkDelay = 1000;
const int chipSelect = 4;

void setup() {
  Serial.begin(9600);
  Serial.println("Starting w5100...");
  if (!Ethernet.begin(mac)) {
    Serial.println("failed");
  } else {
    Serial.println(Ethernet.localIP());
    while (!Serial) {
      ; // wait for serial port to connect. Needed for native USB port only
    }


    Serial.print("Initializing SD card...");

    // see if the card is present and can be initialized:
    if (!SD.begin(chipSelect)) {
      Serial.println("Card failed, or not present");
      // don't do anything more:
      return;
    }
    Serial.println("card initialized.");


    while (Ethernet.begin(mac) != 1)
    {
      Serial.println("Error getting IP address via DHCP, trying again...");
      delay(10000);
    }}}
  

  void loop(){
    int err = 0;

    EthernetClient c;
    HttpClient http(c);

    //err = http.get(kHostname, kPath);
    err = http.post(kHostname, kPath);
    if (err == 0)
    {
      Serial.println("startedRequest ok");

      err = http.responseStatusCode();
      if (err >= 0)
      {
        Serial.print("Got status code: ");
        Serial.println(err);

        // Usually you'd check that the response code is 200 or a
        // similar "success" code (200-299) before carrying on,
        // but we'll print out whatever response we get

        err = http.skipResponseHeaders();
        if (err >= 0)
        {
          int bodyLen = http.contentLength();
          Serial.print("Content length is: ");
          Serial.println(bodyLen);
          Serial.println();
          Serial.println("Body returned follows:");

          // Now we've got to the body, so we can print it out
          unsigned long timeoutStart = millis();
          char c;
          // Whilst we haven't timed out & haven't reached the end of the body
          while ( (http.connected() || http.available()) &&
                  ((millis() - timeoutStart) < kNetworkTimeout) )
          {
            if (http.available())
            {
              c = http.read();
              // Print out this character
              Serial.print(c);

              bodyLen--;
              // We read something, reset the timeout counter
              timeoutStart = millis();
            }
            else
            {
              // We haven't got any data, so let's pause to allow some to
              // arrive
              delay(kNetworkDelay);
            }
          }
        }
        else
        {
          Serial.print("Failed to skip response headers: ");
          Serial.println(err);
        }
      }
      else
      {
        Serial.print("Getting response failed: ");
        Serial.println(err);
      }
    }
    else
    {
      Serial.print("Connect failed: ");
      Serial.println(err);
    }
    http.stop();

    // And just stop, now that we've tried a download
    while (1);

    // make a string for assembling the data to log:
    String dataString = "";

    if (! baro.begin()) {
      Serial.println("Couldnt find sensor");
      return;
    }

    float pascals = baro.getPressure();
    // Our weather page presents pressure in Inches (Hg)
    // Use http://www.onlineconversion.com/pressure.htm for other units

    float pressure = (pascals / 3377);
    Serial.print(pascals);
    Serial.println(" Inches (Hg)");
    dataString += String(pressure);
    dataString += ",";

    float altm = baro.getAltitude();
    Serial.print(altm);
    Serial.println(" meters");
    dataString += String(altm);
    dataString += ",";

    float tempC = baro.getTemperature();
    // now convert to Fahrenheit
    float temperatureF = (tempC * 9.0 / 5.0) + 32.0;
    Serial.print(temperatureF);
    Serial.println(" degrees F");
    dataString += String(temperatureF);
    Serial.println("-------------");

    // open the file. note that only one file can be open at a time,
    // so you have to close this one before opening another.
    File dataFile = SD.open("datalog.txt", FILE_WRITE);

    // if the file is available, write to it:
    if (dataFile) {
      dataFile.println(dataString);
      dataFile.close();
      // print to the serial port too:
      //Serial.println(dataString);
    }
    // if the file isn't open, pop up an error:
    else {
      Serial.println("error opening datalog.txt");
    }

    delay(5000);

    if (! baro.begin()) {
      Serial.println("Couldnt find sensor");
      return;
    }

    delay(50000);
  }
```

Button template for pushing and pulling data:

```

// Pins
const int buttonPin = 2;     // the number of the pushbutton pin
const int ledPin =  3;      // the number of the LED pin

// Variables
int buttonState;         // variable for reading the pushbutton status
int ledState = HIGH;
int lastButtonState = LOW;
long lastDebounceTime = 0;
long debounceDelay = 50;

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
  Serial.begin(9600);

  // set initial LED state
  digitalWrite(ledPin, ledState);
}

void loop() {
  if (ledState == HIGH){
    
    Serial.println("Gathering Data");
    
  }
  if (ledState == LOW){
    
    Serial.println("Pushing Data");
    
  }
  int reading = digitalRead(buttonPin);
  // read the state of the pushbutton value:
  //buttonState = digitalRead(buttonPin);

  // check if the pushbutton is pressed.
  // if it is, the buttonState is HIGH:
  if (reading != lastButtonState) {

    lastDebounceTime = millis();
  }

  if ((millis() - lastDebounceTime) > debounceDelay){

    if (reading != buttonState){
      buttonState = reading;

      if (buttonState == HIGH) {
        ledState = !ledState;
        //change ledState to pushing and pulling data
        Serial.println("Changing State");//prints every change
      }
    }
  }
  digitalWrite(ledPin, ledState);

  lastButtonState = reading;
  
}
```

## Week 6

```
// (c) Copyright 2010-2012 MCQN Ltd.
// Released under Apache License, version 2.0
//
// Simple example to show how to use the HttpClient library
// Get's the web page given at http://<kHostname><kPath> and
// outputs the content to the serial port

#include <SPI.h>
#include <HttpClient.h>
#include <Ethernet.h>
#include <EthernetClient.h>

// This example downloads the URL "http://arduino.cc/"

// Name of the server we want to connect to
const char kHostname[] = "httpbin.org";
// Path to download (this is the bit after the hostname in the URL
// that you want to download
const char kPath[] = "/post?ross=noob";

byte mac[] = { 0xFE, 0xAD, 0xBE, 0xEF, 0xFE, 0xDE };

// Number of milliseconds to wait without receiving any data before we give up
const int kNetworkTimeout = 30 * 1000;
// Number of milliseconds to wait if no data is available before trying again
const int kNetworkDelay = 1000;

void setup()
{
  // initialize serial communications at 9600 bps:
  Serial.begin(9600);

  while (Ethernet.begin(mac) != 1)
  {
    Serial.println("Error getting IP address via DHCP, trying again...");
    delay(10000);
  }
}

void loop()
{
  int err = 0;

  EthernetClient c;
  HttpClient http(c);

  //err = http.get(kHostname, kPath);
  err = http.post(kHostname, kPath);
  if (err == 0)
  {
    Serial.println("startedRequest ok");

    err = http.responseStatusCode();
    if (err >= 0)
    {
      Serial.print("Got status code: ");
      Serial.println(err);

      // Usually you'd check that the response code is 200 or a
      // similar "success" code (200-299) before carrying on,
      // but we'll print out whatever response we get

      err = http.skipResponseHeaders();
      if (err >= 0)
      {
        int bodyLen = http.contentLength();
        Serial.print("Content length is: ");
        Serial.println(bodyLen);
        Serial.println();
        Serial.println("Body returned follows:");

        // Now we've got to the body, so we can print it out
        unsigned long timeoutStart = millis();
        char c;
        // Whilst we haven't timed out & haven't reached the end of the body
        while ( (http.connected() || http.available()) &&
                ((millis() - timeoutStart) < kNetworkTimeout) )
        {
          if (http.available())
          {
            c = http.read();
            // Print out this character
            Serial.print(c);

            bodyLen--;
            // We read something, reset the timeout counter
            timeoutStart = millis();
          }
          else
          {
            // We haven't got any data, so let's pause to allow some to
            // arrive
            delay(kNetworkDelay);
          }
        }
      }
      else
      {
        Serial.print("Failed to skip response headers: ");
        Serial.println(err);
      }
    }
    else
    {
      Serial.print("Getting response failed: ");
      Serial.println(err);
    }
  }
  else
  {
    Serial.print("Connect failed: ");
    Serial.println(err);
  }
  http.stop();

  // And just stop, now that we've tried a download
  while (1);
}

```

## Week 5

```
#include <Dhcp.h>
#include <Dns.h>
#include <Ethernet.h>
#include <EthernetClient.h>
#include <EthernetServer.h>
#include <EthernetUdp.h>
#include <SPI.h>
#include <SD.h>

#include <Wire.h>
#include <Adafruit_MPL3115A2.h>

Adafruit_MPL3115A2 baro = Adafruit_MPL3115A2();
//----------------------------------------------------------------

byte mac[] = { 0x00, 0x00, 0x00, 0x00, 0x00, 0x00 };
const int chipSelect = 4;

void setup()
{
  Serial.begin(9600);
  while (!Serial) {
    ; // wait for serial port to connect. Needed for native USB port only
  }


  Serial.print("Initializing SD card...");

  // see if the card is present and can be initialized:
  if (!SD.begin(chipSelect)) {
    Serial.println("Card failed, or not present");
    // don't do anything more:
    return;
  }
  Serial.println("card initialized.");
}
//-------------------------------------------------------------------
void loop() {
  // make a string for assembling the data to log:
  String dataString = "";
  
  if (! baro.begin()) {
    Serial.println("Couldnt find sensor");
    return;
  }

  float pascals = baro.getPressure();
  // Our weather page presents pressure in Inches (Hg)
  // Use http://www.onlineconversion.com/pressure.htm for other units
  
  float pressure = (pascals/3377); 
      Serial.print(pascals);
      Serial.println(" Inches (Hg)");
        dataString += String(pressure);
            dataString += ",";
  
  float altm = baro.getAltitude();
      Serial.print(altm); 
      Serial.println(" meters");
        dataString += String(altm);
            dataString += ",";
        
  float tempC = baro.getTemperature();
  // now convert to Fahrenheit
  float temperatureF = (tempC * 9.0 / 5.0) + 32.0;
      Serial.print(temperatureF); 
      Serial.println(" degrees F");
          dataString += String(temperatureF);
      Serial.println("-------------");

  // open the file. note that only one file can be open at a time,
  // so you have to close this one before opening another.
  File dataFile = SD.open("datalog.txt", FILE_WRITE);

  // if the file is available, write to it:
  if (dataFile) {
    dataFile.println(dataString);
    dataFile.close();
    // print to the serial port too:
    //Serial.println(dataString);
  }
  // if the file isn't open, pop up an error:
  else {
    Serial.println("error opening datalog.txt");
  }
  
  delay(5000);
}
```

## Week 4

We finished CIRC-10 and hooked up our Ethernet shield. We were able to get an IP address, and we were able to ping our arduino over the network.

```
#include <Dhcp.h>
#include <Dns.h>
#include <Ethernet.h>
#include <EthernetClient.h>
#include <EthernetServer.h>
#include <EthernetUdp.h>
#include <SPI.h>

byte mac[] = { 0x00, 0x00, 0x00, 0x00, 0x00, 0x00 };

void setup()
{
  Serial.begin(9600);
  Serial.println("Starting w5100...");
  if (!Ethernet.begin(mac)) {
    Serial.println("failed");
  } else {
    Serial.println(Ethernet.localIP());
  }
}
void loop()
{

}
```

On Thursday, we hooked up our temp/pressure sensor, and verified that we could get data and output it to the serial monitor. We used this example program: https://github.com/adafruit/Adafruit_MPL3115A2_Library/blob/master/examples/testmpl3115a2/testmpl3115a2.ino

```
#include <Wire.h>
#include <Adafruit_MPL3115A2.h>

// Power by connecting Vin to 3-5V, GND to GND
// Uses I2C - connect SCL to the SCL pin, SDA to SDA pin
// See the Wire tutorial for pinouts for each Arduino
// http://arduino.cc/en/reference/wire
Adafruit_MPL3115A2 baro = Adafruit_MPL3115A2();

void setup() {
  Serial.begin(9600);
  //Serial.println("Adafruit_MPL3115A2 test!");
}

void loop() {
  if (! baro.begin()) {
    Serial.println("Couldnt find sensor");
    return;
  }
  
  float pascals = baro.getPressure();
  // Our weather page presents pressure in Inches (Hg)
  // Use http://www.onlineconversion.com/pressure.htm for other units
  Serial.print(pascals/3377); Serial.println(" Inches (Hg)");

  float altm = baro.getAltitude();
  Serial.print(altm); Serial.println(" meters");

  float tempC = baro.getTemperature();
  // now convert to Fahrenheit
  float temperatureF = (tempC * 9.0 / 5.0) + 32.0;
  Serial.print(temperatureF); Serial.println(" degrees F");
  Serial.println("-------------");

  delay(50000);
}
```