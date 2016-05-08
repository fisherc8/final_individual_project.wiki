![](http://i864.photobucket.com/albums/ab205/WhiteTurkey/stadio%20logo_zpsupwcq2tx.png)

### What is Stadio?
For centuries now, humans have been stretching out tape measures, marking notches on the sides of their doorframe, and standing on those strange platforms in the doctor’s office with the bar resting on top of your head (_which is a stadiometer by the way_). Well Stadio is trying to find not only an easier way to make distance measurements, but also a more sophisticated method for a digital age. It does this by using implementing a very old trigonometric principal: the law of cosines. That combined with an infrared proximity sensor, accelerometer, and a seriously awesome looking laser and you’ve got a handheld  remote tape measure.

##### Background
The idea of laser based measuring isn’t necessarily a new idea. For years now, civil engineers and contractors have been using EDM devices to measure distances, angles, leveling, etc. However this process, known as surveying, implements large, expensive devices- always requiring a tripod. They are very application specific, difficult to operate, and by no means an easy alternative to a standard tape measure. 

### What is Stadio For?
Studio is designed to do the following:
* Measure and display the distance between 2 selected points within the x-z plane.
* Providing an easy to operate “aiming” technique that allows the user to select those points.
* Must be **easier** to use than a standard tape measure.
* All while maintaining a small, lightweight, and inexpensive profile.

### What Design Principals does Stadio use?
As mentioned earlier, the underlying concept of Stadio comes from an old trigonometry idea: the law of cosines. 

![](http://hyperphysics.phy-astr.gsu.edu/hbase/imgmth/lcos.gif)

As long as you have the length of 2 sides of a triangle, and the angle between them, you can calculate the length of the final side using this formula. So when designing the device, it basically comes down to choosing a component for measuring distance and another for measuring angles.

Another consideration that has to be mentioned is in how the user will operate the device. Since the goal is to eliminate tripods and make it as easy as possible to use, I had to carefully consider the motion that this handled system will undergo. At a certain point I realized, in order to maintain consistency and accuracy in the rotation of the remote, I would have to assume that the user fully extends their arm, rotating not about the wrist, but the shoulder joint. This would hopefully prevent unaccounted for change in the angle.

### How does Stadio accomplish its goals?
##### Components
When choosing the primary sensors, it was once again very important that this device  maintains a low cost and small operating size. With these considerations, I concluded the most appropriate solution would be an infrared proximity sensor and 3 axis accelerometer. The proximity sensor is a Sharp GP2Y0A02YK0F Long Range sensor, purchased off of [SparkFun](https://www.sparkfun.com/products/8958) for $15.00.  To measure the angle, a triple axis accelerometer from [SunFounder’s arduino kit](http://www.sunfounder.com/starterkit/arduino/super-kit-v2-0.html) was implemented. Because the device was purchased as part of a larger kit, it is difficult to determine its exact cost, but a similar device could be purchased off [SparkFun](https://www.sparkfun.com/products/9269) for $15.00.

![](http://i864.photobucket.com/albums/ab205/WhiteTurkey/components_zpsnl6j48ix.jpg)

The other pieces to this puzzle are the aiming technique and user interface. To keep things very clear and simple I’m using a 4-digit 7 segment display module. It provides very bright, bold numbers that make it easy to read, lightweight and very cheap (at only [$1.50](https://www.sparkfun.com/products/11406). For the operator to see what points they have chosen to measure, I purchased a 5 mW Green Laser module ([$15](https://www.sparkfun.com/products/9906)). Not only is it relatively low power and lightweight, but it is also **incredibly** easy to see and makes using the device a pleasure and a convenience. Both of these devices were also purchased from SparkFun (_the best place to get electrical components_).

Overall, including a pushbutton, LED, breadboard, etc., this project only cost me about $48.00, maintaining a total price and weight capacity that meets all of my design goals.

_![](http://i864.photobucket.com/albums/ab205/WhiteTurkey/final_bb_zpsu7y05bb9.png)

##### Software Resources
The only major starting points for the software came from [SunFounder’s tutorial page.](http://www.sunfounder.com/learn/Super-Kit-V2-0-for-Arduino/lesson-15-adxl335-super-kit.html) They provided some base code for using the 3 axis accelerometer: reading in serial values and converting those values their equivalent force (in g’s). From this point I used the principals discussed in a [Rutgers College workshop](http://physics.rutgers.edu/~aatish/teach/srr/workshop3.pdf) to convert the force values into the pitch of the device (which is the angle along the x-z axis). Once again, this strategy employs the use of somewhat simplistic geometry and trigonometry.  The key formula is found below:

`float pitch = atan(xAxis/sqrt(pow(yAxis,2) + pow(zAxis,2)));`

Along with this, an Arduino [tutorial](https://www.arduino.cc/en/Tutorial/Smoothing) provided some very useful strategies for signal smoothing, allowing me to acquire a moving averaged version of the sensor’s inputs (both the accelerometer and the proximity sensor). 

All other code was written solely by myself.

### Downfalls / Challenges
In the end, the concepts and components of this device were perfectly implemented. However, there still resided a considerable error compared to measuring with an actual tape measure. For example, I could measure a 200 cm door and get 185 or 190 cm. This error is essentially accounted for in 3 categories:

1. Accuracy of the sensors.
2. Conversion from sensor’s output to physical measurement (i.e. centimeters and degrees).
3. Unmeasured human movement of the device.

The second item on that list proved especially challenging for the proximity sensor. As it turns out, the relationship between the device’s output voltage and recorded distance was not linear, not even exponential. Instead, after rigorous data collection and lots of experimenting, I used Excel’s regression model  to form a 5th degree polynomial equation for converting voltage to centimeters. This equation only maintains accuracy from 20 - 180 cm, and will of course carry additional inaccuracies along the way (even if they are small).

The 3rd item could be completely eliminated with position tracking on the remote. I’ve explored the possibility of converting the accelerometers readings to position via double integration. However, this appears to be a very large topic for modern research and thesis papers. As of now, this concept would only magnify the error, until greater calculation methods or technology presents itself.

### Future goals: where this project could go

If modified further, I would have 2 primary goals: reduce error and improve physical design. The last section explained some areas of improvement for the device’s accuracy. Unless further ground is made on position tracking, the best bet for improving measurements is with better sensors. This brings you into a bit of a controversy though, because one of the goals of this project was to make an **affordable** device, so choosing expensive components could undercut the whole idea of Stadio. But if a balance could be made, then more accurate sensors would be welcomed.

Also, as you can see from the demo video, Stadio is in a rather crude physical shape. A single breadboard acts as the device’s body, with all sorts of exposed wires and resistors popping out from everywhere. On top of that, there’s a rather large Arduino hanging from it’s side, connected to a laptop. If Stadio goes any further beyond this initial build, I would certainly work on a more reasonable, portable design for this device. This could include creating a custom pcb board, 3D printing a body, or choosing smaller components for the infrared proximity sensor or laser.

