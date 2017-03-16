## **CODE PART I: VOLUME CONTROL:**

In order to add a volume control function to the shield, you will need to find an input device that appropriately matches your needs. For mine, I used a potentiometer, because I prefer the motion of a knob to the press of a button. To implement a potentiometer as a volume control, you will need to attach the 5V out of the Arduino to one of the outer pins of the potentiometer, ground the other outer pin, and wire the middle pin to one of the Arduinos analog inputs. The wiring should look similar to this: 

![Arduino Potentiometer Wiring](http://cdn2.bigcommerce.com/server800/a8995/product_images/uploaded_images/arduino-pot-bb.png?t=1407974685)

As far as code goes, you must first define the analog pin as an input. To make my code simpler, I created a new method called VolumeControl() so that I would only have to write one line each time it was called rather than three. This is also very useful if you want to add more things for the code to do while also checking for the volume change. The code I wrote within the method is as follows:

    volumeControl = analogRead(A2);
    volume = (100 - (volumeControl/11));
    musicPlayer.setVolume(volume,volume);

A2 is the analog pin that I chose for my analog input, because I believe A0 and A1 are used by the shield for other purposes, and may interfere. I created the variables volumeControl and volume at the top of the page, which I declared as integers. The first line of code reads the input from the potentiometer and saves it as volumeControl. The second line converts this number into a more usable value for the shield. The shield’s volume has a maximum value of 1 and a minimum value of 100. The potentiometer has a value between 0 and 1024. I divide volumeControl by 11 to ensure that I do not surpass 100, and also to keep the difference of 100 and the calculated number less than 7 in order to not strain the amplifier too hard. In the third line of the method, I declare the volume of the shield using the built-in method. The setVolume method requires two variables, one for the left channel and one for the right. Since I don’t need the balance to be changed at all, I set them both to the same value. 

### [Continue to Code Part II: Song Selection Buttons](https://github.com/Landreej/Landreville_387_Midterm/wiki/Code-Part-II:-Song-Selection-Buttons)
