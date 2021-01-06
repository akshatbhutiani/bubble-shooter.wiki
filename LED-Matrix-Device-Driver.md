# Hardware Design
We use a 32x64 LED matrix consisting of 2048 LEDs arranged in 32 rows and 64 columns each, with each led having separate Red, Green, and Blue LED chips assembled together as a single unit. This 32x64 LED matrix is comprised of 2 of 16x32 led matrices placed vertically to each other. There are different drivers for controlling the corresponding rows and columns each. In order to illuminate a particular led, one needs to access and control the corresponding row and column (just like the coordinate-axis). To change the color of a particular led, each led must be controlled using the driver for that row and column. A layout of pins and connections can be seen below:

| LED Matrix Pins | Connection to the SJTwo Board |
| ------------- | ------------- |
| R0  | Pin 0.1 |
| G0  | Pin 1.1 |
| B0  | Pin 1.4 |
| R1  | Pin 4.28 |
| B1  | Pin 0.6 |
| G1  | Pin 0.8 |
| A | Pin 1.23 |
| B | Pin 1.29 |
| C | Pin 2.1 |
| D | Pin 2.4 |
| CLK | Pin 0.26 |
| STB | Pin 1.31 |
| OE | Pin 1.20 |
| GND | GND |

![LED Matrix Interfacing](https://github.com/akshatbhutiani/bubble-shooter/blob/main/Images/LED_Matrix_Interfacing.png)

# LED Matrix Specifications
* 5V regulated power input
* 4A max (all LEDs on)
* 2.1 mm x 2.1 mm LED size
* 1/16 Scan Rate

# Software Design & Implementation
The game has 3 levels apart from the main menu, Credit scene, and Game-over screen. Just like any other arcade game, the game only starts when you earn credits and it is earned by pressing a button. The game begins with the press of another button. A block of bubbles starts falling down with every turn and finishes if it touches the danger line below. Bubbles, when hit with similar color, get destroyed and the game advances to the next level when all the bubbles on the screen are cleared. There's also a hack to traverse through levels, just press the credit score button and it will do the job for you. But hey, that's a cheat code, so you're a cheater!

**RGB LED Matrix Colors**
| Red | Green | Blue | Color |
| --- | ----- | ---- | ----- |
| 0 | 0 | 0 | White |
| 0 | 0 | 1 | Blue |
| 0 | 1 | 0 | Green |
| 0 | 1 | 1 | Cyan |
| 1 | 0 | 0 | Red |
| 1 | 0 | 1 | Magenta |
| 1 | 1 | 0 | Yellow |
| 1 | 1 | 1 | Black |

### Implementation
1) Initialize the LED matrix by configuring necessary pin directions.
2) Disable Output Enable (OE) GPIO before feeding matrix data
3) Select the required row by setting bits on A, B, C, D GPIO pins.
4) Loop through the pixels (columns) in the selected row and set the pixel color on R, G, B GPIO pins.
5) Set zero on R, G, B GPIO pins to mask that particular pixel.
6) Set and Reset the clock for pushing the R, G, B bits for each column.
7) Issue latch to mark the row's completion and reset the latch before going to the next row.
8) Follow steps 2 to 7 for other rows

```
for (uint8_t row = 0; row < (MAX_ROW); row++) {
     disableOE();
     set_row(row);
     for (uint8_t col = 0; col < MAX_COL; col++) {
       LPC_GPIO0->PIN |= (1 << CLK);
       set_color_bottom(game_matrix[row + (MAX_ROW / 2)][col]);
       set_color_top(game_matrix[row][col]);
       LPC_GPIO0->PIN &= ~(1 << CLK);
     }
     LPC_GPIO0->PIN |= (1 << LAT);
     enableOE();
     LPC_GPIO0->PIN &= ~(1 << LAT);
     enableOE();
     vTaskDelay(1);
}

```
