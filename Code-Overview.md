## **CODE OVERVIEW:**

The code libraries for the VS1053B Codec chip can be downloaded here: 
https://github.com/adafruit/Adafruit_VS1053_Library
They are also included in this repository.

The code needs to be downloaded, unzipped, then moved into the “Libraries” folder of your Arduino software. Once this is done, the Arduino IDE should be able to read the libraries. Provided in these libraries are examples that can be opened from within the Arduino IDE that can serve as a starting point for all projects that use this shield. For a very basic example, I would recommend looking at the “player_simple” example from the VS1053 library, and working through the code to see how everything works in a basic sense. Once you get that example working, you can add interrupts, which are included in the example “player_interrupts.” This example gives you a few options for different kinds of interrupts, and gives a brief explanation of each. I stuck with the most basic form that the code suggested, as I had no need for anything else. 

As a starting point for my project, I got the chip to read and decode a few files and play them simultaneously. From the code, I could change the output volume very easily. To make my project harder, as well as more useful, I added a volume control potentiometer to the code using interrupts. I also added song selection buttons, which play a song based on which button you pressed. 

### [Continue to Code Part I: Volume Control](https://github.com/Landreej/Landreville_387_Midterm/wiki/Code-Part-I:-Volume-Control)