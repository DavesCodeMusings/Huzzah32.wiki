# What is it?
Huzzah32 is an ESP32-based microcotroller from Adafruit. It's got bluetooth, wifi, and a dual-core CPU, and a bunch of hardware interfaces that make it a very popular device for Internet of Things (IOT) and home automation. It's like an Arduino on steroids and it can be programmed and used in a similar fashion.

# Where can I get one?
[Search the Adafruit web site for Huzzah32](https://www.adafruit.com/?q=huzzah32&sort=BestMatch) and you will find a few versions. The core product is the same with the key differentiators being the presence and type of pin headers.

# How can I set it up in the Arduino IDE?
And now we arrive at the good stuff. How can you set up the Huzzah32 to work in everybody's favorite microcontroller development environment, the Arduino IDE? This is based on my experience with a Windows 10 PC and Arduino IED v1.8.

First, reference the [official instructions](https://learn.adafruit.com/adafruit-huzzah32-esp32-feather/using-with-arduino-ide?view=all) from Adafruit. There's a lot of information here and you'll need to scroll a ways and look for the heading "Using with Arduino IDE".

The Adafruit instructions break it down into three steps:
1. A link for the Expressif Arduino repository on GitHub.
2. A download link for a SiLabs CP2104 Driver.
3. A picture of selecting the board in the Arduino IDE.

No offense, but there's more of the web page devoted to soldering the headers than there is to configuring the Arduino IDE. So here are my instructions. (Remember, this is Windows 10 only.)

**Find the ESP32 Board Manager URL**
1. Visit the Expressif Arduino repository to find their [Installation instructions using Arduino IDE Boards Manager](https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md)
2. Find the two links ending in package_esp32_index.json and package_esp32_dev_index.json.
3. Decide if you want stable or cutting edge development and copy that link. (Personally, I went for stable since this is my first ESP32 board.)
4. Copy the appropriate link.

**Configure Arduino Board Manager to use the ESP32 URL**
1. Open the Arduino IDE and verify the version is 1.8 or later.
2. Click File > Preferences.
3. On the Settings tab, look for the field labeled, "Additional Board Manager URLs".
4. Paste in the link copied from the Expressif GitHub site and click OK.

**Skip the SiLabs CP2104 step. I was able to make a connection without installing any additional drivers.**

**Install ESP32 through Board Manager**
1. In the Arduino IDE, click Tools, Board, Boards Manager.
2. Type "ESP32" the _Filter your search..._ field.
3. Find the "esp32 by Espressif Systems" entry and click install.

# Okay, now what?
If you've got everything configured in Board Manager, go ahead and select the ESP32 Huzzah! using the menu, Tools > Board > ESP32 Arduino, and look for Adafruit ESP32 Feather.

With the Arduino IDE open, plug a USB cable between your PC and the Huzzah32. Windows 10 Device Manager should show it as a COM device under "Ports COM & LPT). Mine was COM4. Yours will probably be different, so make sure you look it up. If you don't see anything, maybe you need the SiLabs CP2104 driver after all.

When plugged in, the lights on the Huzzah will start flashing like mad. My understanding is the yellow LED is flashing because I don't have a battery installed on mine. The red LED, I can only assume is flashing as part of the default program running on the ESP32.

Straight out of the box, my board came loaded with some sort of Wifi scanning sketch. Open the Arduino Serial Monitor (Tools > Serial Monitor) and set the baud rate to 115200. You should see a repeating sequence something like this:
```
WiFi scan start
WiFi Scan done
4 networks found
	1: MyFi (-50)*
	2: YourFi (-58)*
	3: Neighbor-Mesh (-81)*
 	4: BusinessGuest (-81)*
```

I tried entering a number for one of the networks hoping it might ask my to enter connection credentials and attach, but no such luck. But, as far as I can tell, everything is working.

# Example Sketches
I figured out the default Huzzah32 sketch is called WiFiScan and it's available in the Arduino IDE under File > Examples and a heading of Examples of Adafruit ESP32 Feather. There are quite a few example sketches to explore.

One of the easiest sketches I've found to start with is called HelloServer. All you have to do is replace the "..." values for ssid and password (use values appropriate for your WiFi access point) and upload it. Start the Arduino serial manager to see the IP address the ESP was given. Once you know the IP, open a browser with http://*IP_ADDRESS* to connect and see the Hello message.
```
hello from esp32!
```

It's not difficult to imagine taking this HelloServer sketch and enhancing it by reading some input pins on the Huzzah32 and reporting their status along with the hello message. A photodetector on an ADC input could report the level of light in the room. 
```
hello from esp32! You left the lights on!
```

Or maybe some machine friendly JSON output.
```
{
  "msg": "hello",
  "lightIsOn": true
}
```

# Next Steps
My ultimate goal is to get the thing attached to my network and communicating with an [MQTT](https://en.wikipedia.org/wiki/MQTT) broker for purposes of home automation. Perhaps a thermistor tucked into my basement chest freezer or a carbon monoxide / combustible gas detector near the furnace and water heater.

So far, I've found an [MQTT example at iotdesignpro.com](https://www.iotdesignpro.com/projects/how-to-connect-esp32-mqtt-broker) that uses the [PubSubClient library](https://www.arduino.cc/reference/en/libraries/pubsubclient/) take input from the serial monitor and publish it to a broker. It also will display any incoming MQTT data as serial text. After modifying the #define macros for my network setup, I was able to publish a test to my Mosquitto MQTT, receive it in Home Assistant, and send a reply.

Here is a [screenshot of that interaction](images/ESP32-HomeAssistant-MQTT.png) with Home Assistant on the left and the Arduino serial monitor on the right. Home Assistant publishes Hello World! and I publish a response by typing it in the serial monitor input field and clicking Send.

As I start writing my own sketches, I will upload them into my GitHub repository. Until then, hopefully this page was helpful for getting things set up.
