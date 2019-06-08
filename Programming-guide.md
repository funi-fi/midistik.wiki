### Funifi Midistik uses audio-bootloader known from eg 8BitMixtape
The microcontroller in the Midistik is the popular Attiny85 in surface mouned package. The chip is preprogrammed with the audiobootloader firmware, but there is no patch running in the current kit version. It is good practice to learn the easy steps for uploading new patch via the audio socket. 

### Upload new patch without Arduino IDE
Coming Soon, for now learn using Arduino IDE, it is the only way to make Midistik control whatever MIDI data you want. 

### Funifi CiiVii uses Arduino IDE for programming
You should be somewhat familiar with Arduino IDE and programming with it to change or develop the code on your FuniFi CiiVii controller. If you are new to this, please learn the basics first from Arduino website and from the Digispark Wiki links below

### Prepare your computer with Arduino IDE and the audio-bootloader
1. Follow the guide from 8BitMixtape wiki:<br>
https://github.com/8BitMixtape/8Bit-Mixtape-NEO/wiki/4_3-IDE-integration

2. Download a base patch<br>
Download a patch from this github repository:<br>
https://github.com/funi-fi/midistik/tree/master/Code/Midistik_03_Volca_Sample_Alpha

3. Prepare the patch for your MIDI device<br>
Decide what MIDI CC data you want to send and on which MIDI channel. These changes you must edit in the code. See you MIDI devices "MIDI implementation chart" for details. The lines in the code are marked, exemple below.

4. Test the audio from your computer<br>
When 8BitMixtape library is added and the board is selected in the Arduino IDE menu, uploading the patch should sound as fax or modem like noise from your computer. 

5. Upload the patch to Midistik<br>
Plug in stereo audio cable between the computer and the Midistik audio socket, adjust the volume to max or almost max (depends bit on your sound card), boot your Midistik, watch the program LED blink and within 5 seconds, upload the code (as sound). You see rapid program LED blinking when the code is being uploaded.

6. Test the patch<br>
Plug the Midistik in your MIDI device and check if the CC parameters you chose are randomised.The frequency of randomisation can be tweaked from the potentiometer, direcly controlling the pause between new MIDI data is sent.

7. Troubleshooting<br>
If you don't hear any effect, reboot the Midistik and double check you are<br>
 - sending on theright MIDI channel
 - your MIDI device is enabled for CC data from external devices
 - you edited the code correctly, matching the MIDI CC speification of your MIDI device

--------------------

### Code example

```c
void loop() {

    // cycle MIDI cc values, eg 71-74, 
    for (uint8_t midiCC = 74; midiCC < 75; midiCC ++) { 
    
    // Optional, send MIDI Clock, commented out for using internal tempo from the MIDI device
    // midiClock();  

    // Randomise midi CC 43-45 on Channel 1 (0xB0)
    midiMsg(0xB0, midiCC, random(0, 127));       

    // Blink LED indicator everytime MIDI message has been sent
    blinke();                                                 

    // Short pause, the potentiometer defines the frequency of MIDI messages
    delay(analogReadScaled());                                
  }
}
```

--------------------

### Resources

Arduino website:<br>
https://www.arduino.cc/

Great MIDI introduction, my inspiration for this product<br>
https://learn.sparkfun.com/tutorials/midi-tutorial/all


