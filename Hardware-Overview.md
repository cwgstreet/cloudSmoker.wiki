# Hardware Overview

My initial project version, cloudsmoker1, was basically a grab bag of readily available and low costs hardware modules from AliExpress: a MCU development board, an ADC breakout board, various connectors, LCD and a rotary encoder module - all wired together on VeroBoard and thrown into a generic data logger enclosure.   Despite this crude and unsophisticated construction, cloudSmoker1 worked reliably for years.

So why revisit the project?  My grown son had picked up the meat smoking hobby, purchasing a larger pellet smoker where he could simultaneously smoke multiple cuts of meat.  He wanted an expanded temperature monitoring system to allow him to monitor several cuts of meat during the same cook where my two channel cloudSmoker1 (pit and meat) monitor was insufficient for his needs. 

When [Hackaday wrote up my cloudSmoker1 project](https://hackaday.com/2022/08/09/smoking-meat-finds-natural-home-in-the-cloud/), common maker community feedback was why build it when I can just buy one cheaply? This completely missed my point -  I never intended cloudSmoker to compete with the multitudes of cost effective commercial temperature monitors out on the market.  It was simply a fun learning tool to help me get into the electronics hobby yet also provide me with a useful and customised tool at the end. 

And so it is with cloudSmoker2.  With temperature monitoring channel expansion as my initial driver, it seemed like a good opportunity to also modernise the project on all fronts: hardware, firmware and backend software stack while providing further learning opportunities.  

Having always admired the Japanese artisan practice of **Kodawari (こだわり)** - pursuit of excellence for its own sake - I set myself the goal to apply the highest level of craftsmanship and forethought into cloudSmoker2 that my current skill levels will allow. My intent is to make a device that works and feels like a professional tool versus a crude hobbyist project like cloudSmoker1. I'll leave it up to you to judge if I met that standard. 

Rather than just detailing my final design (the _**what**_), the intent of the wiki's Hardware Section is to document the _**why**_ behind my choices on hardware selection, design and optimisation. 

It's organised into the following sections
* Power
* Microcontroller  
* Analog Measurement (Thermistors / ADC)
* UI and Peripherals 



 