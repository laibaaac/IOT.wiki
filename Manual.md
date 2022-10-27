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
* [Zapier](https://zapier.com) (Zapier is an online automation tool that connects your apps and services. You can connect two or more apps to automate repetitive tasks without coding or relying on developers to build the integration.)
* Google calendar (to see the schedule of the user)
* Arduino kit (going to be using led light as the signal receiver aka as the heater/ airco)
* Arduino Fastled code

# Method 
First of all i will try to connect Zapier to Arduino, on Zapier google calendar is already linked. When Zapier is linked then you can say i am receiving data from the users google calendar. The next step will be using the data to cool down or heat up the house, in other words led lights reacting to it. 
I will have to modify the fastled code, adding an if else statement to it and setting the data in the if else statement. 

Hopefully this will work out, if not i will be telling in the chapter Error what exactly went wrong. 

# Code



* Error 


* Reflection 



# Sources

 


 

