### The Idea
The idea for this game originally came from farts because I just think they’re funny. Squatting is something that can trigger them so I combined those two things to make this whack-a-mole game. Squatting is also something I enjoy to do, but like any kind of physical activity, it’s always hard to find motivation to actually do it. Through this game I kind of trick people into doing some exercise while they have fun trying to whack the mole and score points with their butts. Motivation is key to keep you going so I chose a song that wakes me up every year played by a live band outside my building on a Sunday during the New York City Marathon; "Eye of a Tiger". 

### The Material
I used a Sharp infrared analog distance sensor to measure the distance of someone’s butt as they squat. The user's butt should aim for the sensor as they squat without actually sitting on it. 
<br>
<br>
<br>
![Sharp Infrared Analog Distance Sensor](https://78.media.tumblr.com/58aee0a460d29d190b7f120d3145e788/tumblr_p10j1s0YoN1v764ndo5_1280.jpg)
<br>
<br>
<br>
The box I’ve drilled the sensor and arduino to is just a random box I bought at Target meant to contain shape magnets that are now on my fridge. The box is meant to protect the sensor and arduino from being crushed under people’s butts.
<br>
<br>
<br>
![Wooden Box Enclosure](https://78.media.tumblr.com/9a3448474048936b00f27494bf1a0fc5/tumblr_p10j1s0YoN1v764ndo6_1280.jpg)
<br>
<br>
<br>
Connecting the sensor to the Arduino was very simple. I just followed the diagram.
<br>
<br>
<br>
![Sensor Connection](http://communityofrobots.com/sites/default/files/images/u1/sharp_ir_arduino_0.jpg?w=240)
<br>
<br>
<br>
![Arduino ](https://78.media.tumblr.com/2bb44b0e9b5d961c6dcb7940b5a27f03/tumblr_p10j1s0YoN1v764ndo9_1280.jpg)
<br>
<br>
<br>
### The Interface
The interface of the game is made up of two p5 rectangles and png images that I mostly got off the web, except for the logo type and score. The color scheme is meant to be bright and vibrant to captures people's attention.
<br>
<br>
<br>
![Sky](https://78.media.tumblr.com/826fb2ff7084c1c4b1a310977089ac28/tumblr_p10j1s0YoN1v764ndo1_400.jpg)
<br>
<br>
<br>
![Mole](https://78.media.tumblr.com/f02ffb9d5734f88b95c7f7fd1956c569/tumblr_p10j1s0YoN1v764ndo2_250.jpg)
<br>
<br>
<br>
![Dirt](https://78.media.tumblr.com/9d9a9a1d18943bc75dc53c9ed102d4f4/tumblr_p10j1s0YoN1v764ndo3_1280.png)
<br>
<br>
<br>
![Interface](https://78.media.tumblr.com/459d65f21fcdb71472e4f54eb5055ca2/tumblr_p10j1s0YoN1v764ndo4_1280.png)
<br>
<br>
<br>
### The Code
The [code](http://alpha.editor.p5js.org/monicaflores10/sketches/SyvPFhTWG) was a challenge for me. It was a process of changing and rearranging code with the very immediate and big help of Chino in order to have the sketch do everything I wanted it to do. In order to get the sketch working, the moles movement and actions had to be placed into functions. My original [code](https://alpha.editor.p5js.org/monicaflores10/sketches/HJNkk4flf) had the mole moving the way I wanted it to but when I would bring in the data from the sensor; the images would not show up and the sketch wouldn't work. Once the code was figured out, the [sketch](https://monicamedp.tumblr.com/post/168576741183/dont-mind-the-construction-noises) ran perfectly and the [game](https://monicamedp.tumblr.com/post/168577080522/whack-a-mole?is_related_post=1) worked great.

### Conclusions
I originally wanted to place the sensor on the floor, but as I tested it on my family I noticed that they have horrible form and in general most people don’t have good squat form. To aid people’s backs, knees and form I decided to place the sensor on a chair. In the future, I would like to make the game more challenging by increasing the speed of the mole as the user gains more points. I would also like to implement a timer so that the score can be of more relevance to the game and between different users. I would also like to improve the look of the physical interaction of the game. Possibly create a different enclosure that will allow me to cover it in dirt but won't disturb the sensor, so that an aspect of the interface can come to life in the physical user interaction.
<br>
Overall, I'm really proud of this game and enjoyed collaborating and making it. The process taught me a lot about p5, sensors, arduinos, and using a power drill carefully.   