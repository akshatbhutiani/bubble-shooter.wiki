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