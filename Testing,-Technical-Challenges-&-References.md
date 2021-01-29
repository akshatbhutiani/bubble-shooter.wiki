# Testing & Technical Challenges
As with any other project, even this threw challenges along the way.
### LED Matrix
* Understanding the matrix and then getting it to run was difficult as proper documentation or resource for the matrix was not available.
* OE pin was not active low and it took us some time to figure it out.
* Ball, after being released by the player, should move in the direction of the pointer and bounce off the border wall.
* A graphics library was developed to print Alphanumeric characters in both horizontal and vertical positions. The driver was designed in a way to simply accept the coordinates of the board, shape, and color of the bubble instead of plotting it manually.

### MP3 Decoder
* Communicating with the decoder using SSP was challenging and took multiple rounds of debugging to start playing the tracks.
* Switching between the songs when levels change also gave some issues. Inputs from SJ2 were enabled to indicate the level change within the state machine, this way when the level changed the respective pin indicated the song to be played.

### Game logic
* First major challenge was to clear all the same colored balls once it was hit by the ball that was launched.
* The second challenge was to figure out an algorithm for the released ball to either get attached or destroyed when it touches the ball-block.
* Designing the functionalities of border walls to bounce the released ball, the wall to come down and be destroyed if the player ball touches it, and aligning with nearby balls were few other challenges faced in game design. A function that scans the ball-block and then returns the number of different colored bubbles present was implemented to identify and destroy all the same colored bubbles. Balls were defined with sticky and player properties and when the player ball encounters the sticky property, stops moving and either sticks to it or destroys it. Similarly, a wall and bounce property was defined to guide the ball. 

# Project Video
[Project demo](https://www.youtube.com/watch?v=Ahn2QugTaZU&feature=youtu.be)

# Conclusion
This project was a fun and strenuous application of our engineering and project management skills.

After completing the driver labs during CMPE 244, we felt confident that we could develop a driver, for the Adafruit LED matrix, without using any third-party libraries. We researched the hardware operations of the LED matrix and how to drive the RGB LED. Once we could control LEDs one at a time, the project evolved from an engineering problem into more of a creative exercise.

Overall I think the biggest lesson that we learned is project management based. We spent a lot of time choosing between various game designs and it forced us to start our final iteration later than we would have liked. However, we bonded together and worked hard, and managed to get the game working.

# Acknowledgment & References
## Acknowledgment
We would like to sincerely thank Professor [Preetpal Kang](https://www.linkedin.com/in/preetpalkang/) for his all-round guidance, feedback, and support. His classroom lectures were significant in imparting knowledge on embedded systems. Further, we would like to thank the ISA team for their advice.

## References used
* [RGB Panel Hookup guide 1](https://learn.sparkfun.com/tutorials/rgb-panel-hookup-guide?_ga=2.111533508.177452041.1605078754-2035904423.1601235282)
* [RGB Panel Hookup guide 2](https://www.mouser.com/datasheet/2/737/32x16-32x32-rgb-led-matrix-1396574.pdf)
* [Shift register datasheet](http://www.rayslogic.com/propeller/Programming/AdafruitRGB/MBI5026.pdf)
* [VS1053B datasheet](https://datasheetspdf.com/pdf-file/640613/VLSI/VS1053B/1)
* [Autodesk Eagle software tutorial](https://www.youtube.com/watch?v=1AXwjZoyNno)
* [Joystick reference](https://www.youtube.com/watch?v=WW-VwLfq2aU&feature=youtu.be)