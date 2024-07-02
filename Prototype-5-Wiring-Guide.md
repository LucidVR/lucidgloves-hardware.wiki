This is a living document, it will be extended over time.

_**### Warning: Pay careful Attention to the HALLS WIRING. They can burn out(DESTROY) your ESP32 chip, if they short the legs together, or you run reverse current through them. Both of these events will run too much power through your chip and literally burn it out(It will be hot to the touch)!!!**_

Wiring prototype 5 is very similar to prototype 4, except that now there are 15 sensors (10 if just flex) instead of only 5 potentiometers. The sensors can be wired exactly the same way as the potentiometers, but since there are so many of them, it will use a lot more analog inputs. Because of this, if you are doing splay and want to have a joystick, you will probably have to use a multiplexer.  

This is what the wiring diagram for that will look like.
![](https://media.discordapp.net/attachments/1047996081910333621/1051160517298888834/image.png?width=1128&height=701)
<img src="https://imgur.com/DfiOquX.jpg" width="1128" height="701">


Now this is pretty big and complicated, but there are some ways that we can simplify this wiring setup so there's less work to do in the long run, and making things more modular so they're easier to swap later. (See the 5 pin connector technique section)

Now, there are a number of ways to connect wires to your hall effect sensors. Soldering directly to them is the most tedious but by far produces the best result.   
![](https://media.discordapp.net/attachments/1047995683732476035/1051229660631007302/IMG_2332.jpg?width=526&height=702) 
<img src="https://imgur.com/wkxoDiJ.jpg" width="526" height="702">

Alternatively, you can try using Dupont connectors instead. They're longer, but they are much thinner than JST connectors so they should help with clearance.

A caution about breadboards: if you use a breadboard in order to split up the 5V and ground from your ESP32 to each of your fingers, make sure that your breadboard is new and hasn't been worn down. I spent two weeks trying to debug what was causing weird noise in my signal only to find out that it was from a bad breadboard. Instead, I prefer to use Dupont daisychaining.   
![](https://media.discordapp.net/attachments/1014992969494974607/1051237762277310514/IMG_3368.jpg?width=526&height=702)
<img src="https://imgur.com/9LEJuAh.jpg" width="526" height="702">

## 5-Pin Connector Technique
In order to simplify the wiring for proto 5, we can make it so that instead of running 3 wires for every sensor (9 wires per finger), we only have to wire 5 wires to each finger, by combining the power and ground for the sensors for each finger. This is also good for modularity because it means it's easy to switch out finger modules. I do this by terminating all of the sensor inputs to a 5-pin JST on the back of the sensorHousing. This is what the square recession on the back of the housing is there for.

Here is how you would wire this:  
![](https://media.discordapp.net/attachments/1047996081910333621/1051235338607153182/IMG_0273.png?width=720&height=701)
<img src="https://imgur.com/BKl13gA.jpg" width="720" height="701">

But how do I get one power/GND wire from the connector to split to three sensors?
By using this magnificent thing called crimp-daisychaining. Specifically, by doing a triple daisy chain. When crimping your JST connector, instead of fitting only one wire into the crimper, fit three wires in the connector instead. This is much easier to do with thinner wire.   
![](https://media.discordapp.net/attachments/1047995683732476035/1051229660228366486/IMG_2312.JPG?width=526&height=702)
<img src="https://imgur.com/6BDXMD1.jpg" width="526" height="702">

Also, using thinner IDE cable is a really good option for wiring this system. Look at how much more low profile it is.   
![](https://media.discordapp.net/attachments/1047995683732476035/1051229659372716072/IMG_2328.jpg?width=526&height=702)
<img src="https://imgur.com/uXhPyEZ.jpg" width="526" height="702">

With this technique, the wiring diagram simplifies to this:
![](https://media.discordapp.net/attachments/1047996081910333621/1051161117583491182/image.png)
![](https://imgur.com/LxOYMna.png)

Wiring diagram made by minystreem with wires:
![](https://lh3.googleusercontent.com/t9Eu2cLYGzcX8aB2bLPTUx9gPXgwrbNGtOCYj1VSxbBe7Xi4kfJrnxFcnvd5yQ5HOpU=w2400)



