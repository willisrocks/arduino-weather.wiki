# Arduino-weather wiki!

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