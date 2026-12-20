# NeoPixel-VU-meter
This is a repository for Hackclub's event, Half-Life. NeoPixel VU meter is a volume unit meter made during week 4 of Half-Life.

A VU (Volume Unit) meter is a device that visually displays the average approximate volume of something.

The microcontroller it will use is the Seeeduino XIAO RP2040.
The microphone it will use is the MAX4466.
The LEDs it will use are the NeoPixel Stick - 8 x 5050 RGB LEDs with Integrated Drivers.

Why I chose these parts:

XIAO RP2040:
This microcontroller has high processing power, and a simple and small footprint both in KiCad and physically. It also has a USB-C port for simple and easy flashing.

MAX4466:
I chose this microphone because it is cheap, power efficient, compact, relatively simple, and has adjustable gain(is able to adjust to quiet/loud rooms which lets the LEDs show the relative volume and not just base it's values off a baseline). It also only uses 1 data pin.

NeoPixel Stick - 8 x 5050 RGB LEDs with Integrated Drivers
I chose this because it can be sufficiently powered by just the microcontroller I chose, along with being cheap and fitting in my $30 budget. It also only requires 1 data pin, unlike larger models, and can be connected with more at a later time very easily. Lastly, it has consistent brightness and color between LEDs, as well as individual colors, which allow different colors and gradients to be used.

I made this project's PCB in KiCad, and the Firmware in Arduino IDE.

There are steps that help you with what to do after getting the components to tune your meter. Before that, though, in Arduino IDE, you will need the Adafruit NeoPixel Library (https://github.com/adafruit/Adafruit_NeoPixel) and the Raspberry Pi Pico/RP2040/RP2350 board in the Boards Manager. After getting these, you will need to select the Seeed Xiao RP2040 Board in the IDE.

How it works (happens many times a second):

1. The microphone(MAX4466) gets and sends the volume of the area around it, and sends it to the microcontroller (XIAO RP2040) through data signals.

2. The signals are interpreted by the microcontroller and compiled into a form that is usable. Then, the microcontroller figures out which and how many LEDs should be lit, and sends them to the LEDs.

3. The LEDs light up based on the signals given by the microcontroller, allowing you to vibe with the music even more!

<img width="782" height="389" alt="Screenshot 2026-11-01 at 10 53 25 PM" src="https://github.com/user-attachments/assets/d7cf42b3-62b6-4bfb-ba25-0c415265ebdc" />
<img width="808" height="314" alt="Screenshot 2026-11-01 at 10 53 32 PM" src="https://github.com/user-attachments/assets/0e3846d9-840e-4fc8-805c-6119e4086e82" />
<img width="1079" height="536" alt="Screenshot 2026-11-01 at 10 53 40 PM" src="https://github.com/user-attachments/assets/359e6fef-3ad4-496e-8d7a-d6bb2ce8eb13" />
<img width="865" height="462" alt="Screenshot 2026-11-01 at 10 53 48 PM" src="https://github.com/user-attachments/assets/de66f38e-62bd-46cf-97b3-3341ae499412" />
