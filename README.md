# Security Alarm Panel
Once at school, we went to the storage room for waste and discarded items, since I’m studying at a technical school, there was mostly electronics there. Basically, an entire security system had been discarded there—it was still functional, but had already been taken out of service. I really liked the security keypad, and since I’d seen a few videos showing that I could build an entire security system using Home Assistant—and since I have Home Assistant—I took the keypad with me to try connecting it to an ESP and integrating it into Home Assistant. In the end, I found out it wouldn’t work because the communication is encrypted and runs on 12V. So it actually came to me—why not create my own security keypad? And not just a keypad, but an entire control panel that would control not only the security system but also other things in smart home.

I really enjoyed this project, it was probably my biggest and longest project yet. Mainly because of the PCB-it’s probably the most complex one I’ve ever designed. And I actually learned a few new things along the way.

## Features
- it uses the [**ESP32-S3**](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf) as the main microcontroller
- Many options for disarming the system: with a passcode, fingerprint, or by tapping an **NFC/RFID** card
- Motion radar for accurate detection of people even when they are not moving
- Automatic brightness adjustment based on lighting in room
- LED strip Backlight
- **3.5inch TFT touchscreen** display
- **5-12V** optional input voltage
- Built-in **battery** for backup power when the main power supply is disconnected
- Port for connecting a **door sensor**
- **Tamper protection** against the cover and panel being torn off the wall
- **Durres Code** and finger print
- Option for a **wired connection** to another control unit
- The option to add sensors, etc. thanks to the expansion connector
- Programming via **USB-C**
- Wireless communication at **868 Mhz** when Wi-Fi is being jammed by a jammer
- **Buzzer** for audion feedback
- Monitoring the main power supply, battery charging, UPS, etc.
- And more
