Before completing the subject IoT , we have to make a manual about the technical side of the chosen concept.
Here I show how my concept is connected to the internet.

# Introduction
My chosen concept is a smart home assistant for the cooling/heating system in the house. It's called Haava.
You can connect different devices to Haava, air conditioning, fan, heater, floor heating and even windows.
The product first looks at the house temperature, after assessing  the house temperature, the devices are switched on. The higher/lower the temperature is, the higher/lower the ventilation system will be .
Haava is linked to the user's google calendar, so will Haava know when the user comes home. The cooling/heating in the house is switched on exactly one hour in advance.
The user can operate Haava via various devices and Haava can also be operated in the old-fashioned way.
This way the user always ends up in a heated/cooled house.

# Link with the internet
First of all Haava is linked with google calendar, Haava needs to see the schedule of the user. After receiving the schedule of the day, Haava will have to control the equipment according to the temperature. For that we need a temperature monitor. The temperature in the house has to be constantly measured, in order to provide the house the right heating/ cooling. 
So Haava is connected with the internet by getting data from google calendar and monitoring the right temperature to be able to use the right equipment. 
See picture below te get a better view.

![image](https://user-images.githubusercontent.com/94360732/198185218-efe57289-bec4-4d8a-bd29-30571b0f6f36.png)

In the following paragraphs i will be doing research about how i can receive data from google calendar and send it to the cooling/ heating system. This will not be easy because there are different API's connected and in order to work i have to combine them all. 

# Supplies
* Google calendar (to see the schedule of the user)
* Google app script (to connect google calendar)
* Arduino kit (going to be using led light as the signal receiver aka as the heater/ airco)
* Arduino Fastled code
* Zappier 

# Method 
First of all i will try to connect google calendar to Arduino. When google calendar is linked, Then you can say i am receiving data from the users google calendar. The next step will be using the data to cool down or heat up the house, in other words led lights reacting to it. 
I will have to modify the fastled code, adding an if else statement to it and setting the data in the if else statement. 

Hopefully this will work out, if not i will be telling in the chapter Error what exactly went wrong.

I will try out 2 methods through google script and zapier (see down below in error) 

# Code
I got the code to connect google calendar through https://github.com/SensorsIot/Reminder-with-Google-Calender. He also has an tutorial how to implement the code https://www.youtube.com/watch?v=sm1-l5-z3ag&t=467s

**How to**
To start grab your arduino board, LEDstrip and usb kabel (to connect to the laptop). Now we will start putting the wires of the LEDstrip on the board, so we can succesfully upload the code and let the LEDstrip work. 
First of all connect the board with the usb kabel
Put the 5V wire (ledstript) on 3V3 (arduino board) 
The middle wire Din (LEDstrip) on D5 (arduino board)
The GND (LEDstrip) wire on GND (arduino board)

![img width="350" f5a42c4c-8319-4cd0-b62d-29340eb2b4a8](https://user-images.githubusercontent.com/94360732/216522825-db4e8481-c5da-476d-b1f0-f1dad0828b61.jpg)
![img width="350" 94fe6a03-f624-42cd-9484-2d8ce27b2666](https://user-images.githubusercontent.com/94360732/216522849-f4811dac-3a1f-4c3c-80ca-795e1ddb92c8.jpg)
![img width="350" 687eb419-9b63-415b-ada5-28bc6c407cb2](https://user-images.githubusercontent.com/94360732/216522865-6a7cf0c3-8410-40be-9b15-8c891835c232.jpg)


**Common problems **
* The wires aren't connected properly to the board, if they are not connected properly to the board, check again if the wires are intact with the LEDstrip. Also check if they are rightfully connected to the board. (check the pictures above)
* Another mistakes can be that the board isn't connected to the laptop/ pc. restart the arduino program, try restarting the device or trying to plug the arduino board through another portal. 

# Code
Open your arduino and create a new file (check if the board and port is connected, go to tools!!)
1. Sketch > include library > Manage Libraries…
1. Install Neopixel - By Adafruit 


**Fastled code** 

Put this code in your arduino file

```
#include <FastLED.h>

// How many leds in your strip?
#define NUM_LEDS 17

// For led chips like WS2812, which have a data line, ground, and power, you just
// need to define DATA_PIN.  For led chipsets that are SPI based (four wires - data, clock,
// ground, and power), like the LPD8806 define both DATA_PIN and CLOCK_PIN
// Clock pin only needed for SPI based chipsets when not using hardware SPI
#define DATA_PIN 3
#define CLOCK_PIN 13

// Define the array of leds
CRGB leds[NUM_LEDS];

void setup() { 
    // Uncomment/edit one of the following lines for your leds arrangement.
    // ## Clockless types ##
    FastLED.addLeds<NEOPIXEL, DATA_PIN>(leds, NUM_LEDS);  // GRB ordering is assumed
    // FastLED.addLeds<SM16703, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<TM1829, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<TM1812, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<TM1809, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<TM1804, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<TM1803, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<UCS1903, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<UCS1903B, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<UCS1904, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<UCS2903, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<WS2812, DATA_PIN, RGB>(leds, NUM_LEDS);  // GRB ordering is typical
    // FastLED.addLeds<WS2852, DATA_PIN, RGB>(leds, NUM_LEDS);  // GRB ordering is typical
    // FastLED.addLeds<WS2812B, DATA_PIN, RGB>(leds, NUM_LEDS);  // GRB ordering is typical
    // FastLED.addLeds<GS1903, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<SK6812, DATA_PIN, RGB>(leds, NUM_LEDS);  // GRB ordering is typical
    // FastLED.addLeds<SK6822, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<APA106, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<PL9823, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<SK6822, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<WS2811, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<WS2813, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<APA104, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<WS2811_400, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<GE8822, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<GW6205, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<GW6205_400, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<LPD1886, DATA_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<LPD1886_8BIT, DATA_PIN, RGB>(leds, NUM_LEDS);
    // ## Clocked (SPI) types ##
    // FastLED.addLeds<LPD6803, DATA_PIN, CLOCK_PIN, RGB>(leds, NUM_LEDS);  // GRB ordering is typical
    // FastLED.addLeds<LPD8806, DATA_PIN, CLOCK_PIN, RGB>(leds, NUM_LEDS);  // GRB ordering is typical
    // FastLED.addLeds<WS2801, DATA_PIN, CLOCK_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<WS2803, DATA_PIN, CLOCK_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<SM16716, DATA_PIN, CLOCK_PIN, RGB>(leds, NUM_LEDS);
    // FastLED.addLeds<P9813, DATA_PIN, CLOCK_PIN, RGB>(leds, NUM_LEDS);  // BGR ordering is typical
    // FastLED.addLeds<DOTSTAR, DATA_PIN, CLOCK_PIN, RGB>(leds, NUM_LEDS);  // BGR ordering is typical
    // FastLED.addLeds<APA102, DATA_PIN, CLOCK_PIN, RGB>(leds, NUM_LEDS);  // BGR ordering is typical
    // FastLED.addLeds<SK9822, DATA_PIN, CLOCK_PIN, RGB>(leds, NUM_LEDS);  // BGR ordering is typical
}

void loop() { 
  // Turn the LED on, then pause
  leds[0] = CRGB::Red;
  FastLED.show();
  delay(500);
  // Now turn the LED off, then pause
  leds[0] = CRGB::Black;
  FastLED.show();
  delay(500);
}
```
# Not working? 
After this you should have a LEDstrip that lights up! 
* if not look at the code again and try uploading it again. 
* Also look if the board is connected go to tools and check the board and port. 
* look if the board and wires are connected properly. 


# Error 
1. Zapier was being recommended to me for using google calendar, it is a tool that helps you automate repetitive tasks between two or more apps—no code necessary. supposedly you can easily link google calendar with arduino. So i tried it, i was following this tutorial, i could not find that much about connecting zapier google calendar to arduino thttps://learn.adafruit.com/gmailbox/zapier-setup. I created an account on Zapier, i connected my simpel google calendar to zapier. 
<img width="300" alt="Schermafbeelding 2023-02-03 om 07 15 13" src="https://user-images.githubusercontent.com/94360732/216526347-2fb1993b-83bb-4aa6-8cea-a28e28bcd63c.png">

After putting my google calendars details and connecting it through zapier, i think i got an example code?
<img width="1321" alt="Schermafbeelding 2023-02-03 om 07 16 30" src="https://user-images.githubusercontent.com/94360732/216526520-ed9df6aa-98e0-4af1-914d-6fa54f4c256c.png">

Then i tried to connect it with arduino, but i couldn't find the arduino
<img width="820" alt="Schermafbeelding 2023-02-03 om 07 18 15" src="https://user-images.githubusercontent.com/94360732/216526798-b2f3f95e-42d0-4c7b-b7f7-35291e85a81b.png">

Yeah from there i didn't know where to go, because all i could see is an example code that i can't use. The example is a basic code and my details aren't in it. I was trying to find new articles about connecting the arduino (because they underwent new changes), but sadly enough i couldn’t find them. So i had to give up sadly

2. Because the zapier method didn't work out i went with the google calendar option, but there was also an error. I couldn't run the code in google app script, i kept getting this error. I googled this and it means the variables aren't correct, i tried everything even tried to put my own variables, but it wasn't working out. 

<img width="1111" alt="Schermafbeelding 2022-10-27 om 14 12 34" src="https://user-images.githubusercontent.com/94360732/198281103-00c12ab8-aeed-40ff-8a66-adc6b1c8994a.png">


<img width="886" alt="Schermafbeelding 2022-10-27 om 14 07 19" src="https://user-images.githubusercontent.com/94360732/198280128-285715f2-657f-4bc5-b068-b96a899cbe8a.png">

I also tried to run the debugger and it also stated that the value was undefined, but that doesn't make any sense because it's defined if you scroll up. 

<img width="286" alt="Schermafbeelding 2022-10-27 om 14 11 23" src="https://user-images.githubusercontent.com/94360732/198281015-c0044180-2ab1-42cd-adea-4786756383cc.png">



I was so frustrated that i gave up. 

# Reflection 
I didn't honestly spend that much time, if i had taken the whole week, maybe i could have figured out how to exactly work with google calendar  and how to connect it. Also i would have taken more time to do more research about this method, because i wanted to use Zapier also but i just couldn't figure it out. My C++ skills are really bad, but i wanted to more with arduino and learn more about it, i did eventually dive deeper then ubicomp. I am still sad that it didn't work out, but next time i know how to do it better.  


# Sources
To connect google calendar with arduino i used this tutorial.
https://github.com/SensorsIot/Reminder-with-Google-Calender
https://youtu.be/sm1-l5-z3ag
https://www.youtube.com/watch?v=sm1-l5-z3ag&t=467s

To connect to zapier
thttps://learn.adafruit.com/gmailbox/zapier-setup


 


 

