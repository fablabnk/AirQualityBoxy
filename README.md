<!-----

You have some errors, warnings, or alerts. If you are using reckless mode, turn it off to see useful information and inline alerts.
* ERRORs: 0
* WARNINGs: 0
* ALERTS: 2

Conversion time: 8.841 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs™ to Markdown version 2.0β2
* Mon Feb 09 2026 05:43:52 GMT-0800 (Pacific Standard Time)
* Source doc: Mohit Bhoite's Air Quality Boxy
* Tables are currently converted to HTML tables.
* This document has images: check for >>>>>  gd2md-html alert:  inline image link in generated source and store images to your server. NOTE: Images in exported zip file from Google Docs may not appear in  the same order as they do in your doc. Please check the images!

----->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 0; ALERTS: 2.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>
<a href="#gdcalert2">alert2</a>

<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>


**Aim**

Recreate Mohit Bhoite’s [Air Quality Boxy](https://bhoite.com/sculptures/air-quality-boxy/) circuit sculpture using an ESP32-C3 SuperMini

**BOM**

There are just 5 components needed:



* [ESP32-C3 SuperMini](https://dl.artronshop.co.th/ESP32-C3%20SuperMini%20datasheet.pdf) microcontroller (use this instead of original Particle Photon)
* [Adafruit CCS811](https://learn.adafruit.com/adafruit-ccs811-air-quality-sensor) Air Quality Sensor Breakout
* 0.91" [128X32 OLED I2C Display](https://www.berrybase.de/en/product-datasheet/019234a3e41f7015bf626ce6cfd1b83e/create?srsltid=AfmBOoqnTpTHCxEZinhejU7CWQqqJeHDibJP3t4H34492QD9yzlSK2CZ)
* Buzzer
* [USB C Breakout](https://de.aliexpress.com/item/1005009922109066.html) (just for powering the sculpture from the bottom)

**Circuit Connections (Schematic)**

Make a schematic in Kicad of this (DONE), assemble parts and breadboard it:



* USB Power: Micro-USB Breakout VCC (5V) → ESP32-C3 VIN pin
* Common Ground: Micro-USB GND → ESP32-C3 GND → OLED GND → CCS811 GND
* Logic Power: Photon 3V3 pin → OLED VCC → CCS811 VIN
* SDA (Serial Data): ESP32-C3 GPIO 8 → OLED SDA → CCS811 SDA
* SCL (Serial Clock): Photon GPIO 9 → OLED SCL → CCS811 SCL
* CCS811 WAKE → Connect to GND
* Buzzer: Positive LED to ESP32-C3 digital pin. Negative leg to GND

**Structural Design**

The aim is to print 2D paper templates to measure the brass wire lengths against



* The design will have to change to accommodate the ESP32-C3
* We have no design files to work with, so reverse engineer from [images](https://bhoite.com/sculptures/air-quality-boxy/)
* Make a FreeCad model of the and export different faces

Make a FreeCAD using models from GrabCAD



* [https://grabcad.com/library/mc-esp32-c3-super-mini-black-pink-red-1](https://grabcad.com/library/mc-esp32-c3-super-mini-black-pink-red-1)
* [https://grabcad.com/library/adafruit-cs811-air-quality-sensor-1](https://grabcad.com/library/adafruit-cs811-air-quality-sensor-1)
* [https://grabcad.com/library/0-91-128x32-oled-display-1](https://grabcad.com/library/0-91-128x32-oled-display-1)
* [https://grabcad.com/library/3-3v-5v-buzzer-1](https://grabcad.com/library/3-3v-5v-buzzer-1)
* [https://grabcad.com/library/usb-c-female-jrc-b008-1](https://grabcad.com/library/usb-c-female-jrc-b008-1) (not ideal, but close)

Observations from reverse-engineering the original structural design



* Different gauges of copper are used for different elements
    * Likely 20AWG/0.8mm for frame, 22 AWG/0.6mm for signals
    * I can get 18AWG/[1.0mm](https://www.obi.de/p/8638512/bindedraht-basic-messing-1-0-mm-x-7-m) and 26AWG/[0.4mm](https://www.obi.de/p/7615081/messingdraht-staerke-0-4-mm-laenge-20-m) locally (OBI)

Connections

Frame is used for GND

Power & Ground:



    * USB Breakout 5v to Proton VIN (one bend then directly up)
    * USB Breakout GND to Frame (can’t see but must be)
    * Proton 3V3 to CCS811 3V3 (three bends)
    * Proton 3V3 to OLED VCC Pin 3 (three bends, soldered to previous wire)
    * Proton GND to frame
    * CCS811 GND to frame
    * OLED GND (bottom pin 4)
    * Buzzer GND (-) to frame

Signals:



    * CCS811 RST to frame (GND)
    * I see a cap under CCS811
    * CCS811 SDA to Proton SDA
    * Proton TX (!) to buzzer +, buzzer - (GND) to frame
    * OLED SDA (top pin 1) 
    * OLED SCA (pin 2)



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")


Dimensions

Here is the technical breakdown you need to replicate Mohit Bhoite’s **Air Quality Boxy (2019)** 


### 🛠️ Bill of Materials (BOM)

The Air Quality Boxy is built around the **Particle** ecosystem and standard hobbyist components:



* **Microcontroller:** [Particle Photon](https://www.google.com/search?q=https://www.particle.io/photon/) (Original version).
* **Gas Sensor:** [Adafruit CCS811 Air Quality Sensor Breakout](https://www.adafruit.com/product/3566).
* **Display:** 128x64 or 64x32 **I2C OLED Display** (likely SSD1306 or SH1106).
* **Main Frame:** **20 AWG half-hard brass wire** (Bhoite prefers brass for its rigidity and "gold" aesthetic).
* **Faceplate:** Custom-milled brass plate (Bhoite used a Bantam Tools Desktop Milling Machine).
* **Base:** Polished walnut or cherry wood block.
* **Misc:** 0.1" pitch headers (stripped), standard resistors (often 1/4W for structural visibility), and a micro-USB breakout for power at the rear.


### 

---
📐 Design Files & Wire Templates

Mohit does not typically provide a downloadable PDF template for this specific build. Instead, he uses a **"1:1 Scale Template"** workflow that you can replicate:



1. **The Jig:** He often uses 3D-printed jigs to hold components (like the OLED or sensor) in place while soldering. You can design a simple "negative" of your components in Fusion 360 and print it. \

2. **The Template:** To get the exact lengths, he prints a 1:1 top-down and side-view diagram of the circuit.
    * **Pro-tip:** Draw your "circuit" in a 2D vector program (like Illustrator or Inkscape) or a CAD tool. Print it out, tape it to a wooden board, and use it as a guide to bend your brass wire.
3. **The Faceplate:** The faceplate for Boxy was milled from a 1/16" brass sheet. If you don't have a mill, you can use a laser-cut acrylic plate or a hand-cut thin brass sheet.


### 

---
💻 Firmware

The firmware for Air Quality Boxy has not been published to a dedicated GitHub repo, but it follows a standard logic loop:



* **Libraries:** It uses the Adafruit_CCS811 library and a standard OLED library (like Adafruit_SSD1306).
* **The Logic:** The Photon fetches data from the CCS811 over I2C. The OLED display shows "eye animations" that change based on the $eCO_2$ and $TVOC$ levels.
    * **Low values:** Happy/Sleeping eyes.
    * **High values:** Wide/Alarmed eyes.
* **Connectivity:** Since it uses a Particle Photon, the data is likely pushed to the Particle Console via Particle.publish() for remote monitoring.

    [!TIP]


    To recreate the "look" of the solder joints, use a **50W+ soldering station** and plenty of **flux**. After soldering, Bhoite often uses **#0000 steel wool** or a fiberglass scratch brush to polish the brass and remove oxidation before applying a clear coat.



### Learning the Technique

If you want to see the exact tools and bending techniques he uses (which apply directly to the Boxy sculpture), this talk from the Hackaday Superconference is the definitive guide.

[Mohit Bhoite: Building Free-Formed Circuit Sculptures](https://www.youtube.com/watch?v=LqVFxNFGNbc)

In this video, Mohit explains the specific pliers, wire gauges, and template-making processes he used to create his most iconic sculptures like the Air Quality Boxy.

Would you like me to help you find the specific 3D CAD files for a similar "Lander" style base if you're planning to modify the Boxy design?


### Replacing the Photon

In Mohit Bhoite’s **Air Quality Boxy**, the **Particle Photon** acts as the central brain. Because Bhoite works for Particle, he uses their hardware to combine high-level internet connectivity with the minimalist aesthetic of freeform wiring.


### 

---
🧠 What is the Particle Photon doing?

In the specific context of the "Boxy" sculpture, the Photon performs four main tasks:



* **I2C Master:** It communicates with the CCS811 sensor and the OLED display over a shared two-wire bus (SDA/SCL).
* **Logic & Animation:** It processes the air quality data (eCO2 and TVOC levels) and translates them into "eye" animations on the screen.
* **Power Management:** It takes the 5V input from the micro-USB and regulates it to **3.3V** to power the sensor and display.
* **Cloud Connectivity:** It uses the Particle Cloud to send data logs or allow you to check the air quality of your room via a mobile app/web dashboard without writing your own server code.


### 

---
🔄 How hard is it to swap for something else?

Swapping the microcontroller is technically easy in terms of code, but **physically challenging** because of the "sculpture" aspect.


#### 1. The Physical Challenge (Hard)

In a circuit sculpture, the wire lengths are measured down to the millimeter to fit the specific pinout of the board.



4. **Pin Compatibility:** If you swap to an **Arduino Nano** or an **ESP32**, the pins for $3.3V$, $GND$, $SDA$, and $SCL$ will be in different locations.
5. **Frame Redesign:** You cannot simply "drop in" another board. You would need to redesign the entire brass wire skeleton to reach the new pin positions.


#### 2. The Electrical Challenge (Moderate)



1. **Voltage:** The Photon is a **3.3V logic** device. If you switch to an older 5V Arduino (like the Uno or Nano), you might fry the CCS811 sensor or the OLED display.
2. **Best Alternative:** Use an **ESP32-C3 SuperMini** or a **Seeed Studio XIAO**. They are even smaller than the Photon and operate at 3.3V, making them perfect for this scale.


#### 3. The Software Challenge (Easy)

The code for this project is roughly 90% standard Arduino-compatible C++.



* **Libraries:** The Adafruit libraries for the CCS811 and the OLED (SSD1306) work perfectly on almost any modern microcontroller.
* **Missing Features:** You would lose the "plug-and-play" Particle Cloud. You’d need to use **Blynk**, **ESPHome**, or **MQTT** if you still want to see the data on your phone.


### 

---
💡 Summary Table: Alternative Microcontrollers


<table>
  <tr>
   <td><strong>Alternative</strong>
   </td>
   <td><strong>Difficulty</strong>
   </td>
   <td><strong>Why?</strong>
   </td>
  </tr>
  <tr>
   <td><strong>ESP32-C3 SuperMini</strong>
   </td>
   <td><strong>Easy</strong>
   </td>
   <td>Very tiny, 3.3V, has WiFi/Bluetooth. Fits the aesthetic perfectly.
   </td>
  </tr>
  <tr>
   <td><strong>Seeed Studio XIAO</strong>
   </td>
   <td><strong>Easy</strong>
   </td>
   <td>Smallest footprint. Great for "tight" sculptures.
   </td>
  </tr>
  <tr>
   <td><strong>Arduino Nano</strong>
   </td>
   <td><strong>Hard</strong>
   </td>
   <td>5V logic (dangerous for sensors) and very long/bulky for this design.
   </td>
  </tr>
  <tr>
   <td><strong>Raspberry Pi Pico W</strong>
   </td>
   <td><strong>Medium</strong>
   </td>
   <td>Powerful and 3.3V, but significantly larger than the Photon.
   </td>
  </tr>
</table>




<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")



### Circuit connections

Since Mohit Bhoite’s sculptures are "wire-as-trace," the circuit is functionally a single **I2C bus** where everything shares the same clock and data lines.

Here is the best-guess "schematic" of connections for the **Air Quality Boxy**, assuming you are using the original Particle Photon and the Adafruit CCS811 breakout.


### ⚡ Power & Ground (The Structural "Rails")

In this build, the outer frame usually serves as the **Ground (GND)** or **Power (VCC)** rail to provide rigidity.



* **USB Power:** Micro-USB Breakout VCC (5V) → Photon VIN pin.
* **Common Ground:** Micro-USB GND → Photon GND → OLED GND → CCS811 GND.
* **Logic Power:** Photon 3V3 pin → OLED VCC → CCS811 VIN.


### 

---
🛰️ The I2C Data Bus

Both the sensor and the screen talk to the Photon on the same two wires.



6. **SDA (Serial Data):** Photon D0 → OLED SDA → CCS811 SDA.
7. **SCL (Serial Clock):** Photon D1 → OLED SCL → CCS811 SCL.


---


### ⚠️ The "Secret" Sensor Connection

The CCS811 sensor has a specific pin that **must** be connected for it to work, which is often a point of failure for builders:



3. **WAKE Pin:** CCS811 WAKE → **Connect to GND**.*Note: On the Adafruit breakout, the sensor will not communicate over I2C unless this pin is pulled low (connected to ground).*