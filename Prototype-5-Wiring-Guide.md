This is a living document, it will be extended over time.

Wiring prototype 5 is very similar to prototype 4, except that now there are 15 sensors (10 if just flex) instead of only 5 potentiometers. The sensors can be wired exactly the same way as the potentiometers, but since there are so many of them, it will use a lot more analog inputs. Because of this, if you are doing splay and want to have a joystick, you will probably have to use a multiplexer.  

This is what the wiring diagram for that will look like.
![](https://media.discordapp.net/attachments/1047996081910333621/1051160517298888834/image.png?width=1128&height=701)

Now this is pretty big and complicated, but there are some ways that we can simplify this wiring setup so there's less work to do in the long run, and making things more modular so they're easier to swap later. (See the 5 pin connector technique section)

Now, there are a number of ways to connect wires to your hall effect sensors. Soldering directly to them is the most tedious but by far produces the best result.   
![](https://media.discordapp.net/attachments/1047995683732476035/1051229660631007302/IMG_2332.jpg?width=526&height=702)  
Alternatively, you can try using Dupont connectors instead. They're longer, but they are much thinner than JST connectors so they should help with clearance.

