## *CODE PART II: SONG SELECTION BUTTONS:*

Another addition to the base code I added was the song selection buttons. These are a series of three buttons which, when pressed, determine the song that will play. To implement these using a simple momentary button with two legs, you must connect one of the legs to 5V, and the other leg to a digital input on the Arduino. You must ground the second leg through a 10kOhm Resistor. The wiring should look like this, although a different input pin must be used.

![Button Wiring](https://www.arduino.cc/en/uploads/Tutorial/button.png)
For my example, I used three buttons to control three songs. To do this, simply repeat the process above three times, making sure not to use any of the same rows as a previous button. In order to not interfere with the shield, I used digital pins 5, 8 and 9, as these pins are unused by the shield. To simplify things for future expansion, I created variables that store the value of my input pins, called button1, button2, and button3. 

    int button1 = 5;  
    int button2 = 8;  
    int button3 = 9;  

### [Continue to Finished Project](https://github.com/Landreej/Landreville_387_Midterm/wiki/Finished-Project)

These variables must be initialized before the setup function in the example code. In the setup function, the pins must each be set as input pins.

    void setup() {  
      pinMode(button1, INPUT);  
      pinMode(button2, INPUT);  
      pinMode(button3, INPUT);  
    …

These button values will be read by the Arduino using simple “if” statements in order to change the song selection. This is done within the “loop” function, as such:

    void loop() {    
      if (digitalRead(button1) == HIGH){  
          musicPlayer.startPlayingFile("track001.mp3");  
          while(musicPlayer.playingMusic){  
              VolumeControl();  
          }  
          delay(1000);  
       }  
       if (digitalRead(button2) == HIGH){  
          musicPlayer.startPlayingFile("track002.mp3");  
          while(musicPlayer.playingMusic){  
              VolumeControl();  
          }  
          delay(1000);  
        }  
        if (digitalRead(button3) == HIGH){  
           musicPlayer.startPlayingFile("track003.mp3");  
           while(musicPlayer.playingMusic){  
              VolumeControl();  
           }  
           delay(1000);  
        }  
    }  

The VolumeControl() Function calls the function discussed in the previous page, which allows for the volume to be changed while each song is playing. This code does not allow you to choose a new song until one second after the previous song has completed. 
