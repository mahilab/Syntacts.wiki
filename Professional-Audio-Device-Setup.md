This page is designed to help step new users through the setup of an audio card with a digital soundboard. We used the MOTU [UltraLite-mk4 ](http://motu.com/products/proaudio/ultralite-mk4) because we can take advantage of the 64 computer I/O channels and the 10 analog out ports to run 10 different channels of tactors. This system is designed to operate sound equipment, so the interface uses "large console style mixing" which can be confusing for anybody unfamiliar with it. Thus, this information should be sufficient to configure the soundboard to operate with Syntacts. 

## Software
You will need the software compatible with your hardware. The software needed for MOTU devices is called MOTU Pro Audio and is available [here .](http://motu.com/proaudio/index.html) Download and install the software before plugging in your hardware.

## MOTU Discovery
In order for your computer to find the hardware, first plug it in to power and USB. Turn on the device by depressing the "Main Vol" button on the front of the console. It will take a few minutes to boot and then for the computer to recognize the device. Open MOTU Discovery on your computer and wait for the device to appear. This is how you can verify the computer has recognized the hardware properly. 

## Pro Audio Control
Once the computer has recognized the device, you can now start configuring it to do what you need. The "soundboard" is located onboard the hardware, so once you set it up it will remain the same between uses and computers, and you will also need to access it through a web browser. You can either press the "Open Pro Audio Control" button in MOTU Discovery or type "localhost:1280" into your browser search bar. 

These instructions assume this is the first time you have configured this piece of hardware. If you have changed settings before, it is highly recommended that you scroll to the bottom of the device page and preform a factory reset. This is what you will see when you open Pro Audio properly for the first time. 
[[images/quick_setup.png|height = 500px]]

You can change these now or later. When you are happy, click OK.
Now you will see the device page as shown below. 

[[images/PAC_home.png|height = 500px]]

Begin inside the red square and set:
1. Sample Rate = 44100
2. Host Buffer Size = 16 samples
3. Host Safety Offset = 16 samples

Now proceed to the "Mixing" page found on the left sidebar. It will initially look like:

[[images/mixing_init.png|height = 500px]]

Inside the red box, start under controls. The only option you need is "Aux Sends". Under Mixer Inputs, you will need to have "From Computer 1-2" and "Analog 1" thru "Analog 6" selected. If you need more channels it is possible to use other input channels and attach them to other computer channels and this will be explained later. Under Mixer Outputs, select "Aux 1-2", "Aux 3-4", "Aux 5-6", and "Aux 7-8". This gives you 8 output channels as well, again you can do more on this device if needed. Now your screen should look like:

[[images/mixing_2.png|height = 500px]]

At the top you are able to name each channel based on what you will assign it to. We use "AI" for analog inputs and "AO" for analog outputs. This can be done at any time. 

Next look in the yellow box and click any blue double dots you see on the channels until they are all single. This un-pairs channels so that you can assign each channel individually. You may ignore the dots in the Monitor and Main Mix channels as these are used for speakers, but we have no need for them.

In the red box in the image is the button to attach each button to data. On the input channels, you will want to attach the far left channel to "Computer 1", next to "Computer 2", and so on for the number to tactor channels. These are what we name AI1-6. For the output channels you will need to attach the first one to "Analog 1" and so on. These we name "AO1"-"AO6". 

Now use the "Aux Sends" that are displayed to match the input channels to the output channels. We send AI1 to AO1 and so on until AI8 = AO8. Set the gain here to 0 dB, which means the system will send the signal from AI1 and not amplify or attenuate it when it sends it to AO1. We use 0 dB as the default gain through the rest of the tutorial. 

Continuing down the board you will see "S" and "M". "S" is for solo, which is another feature specific for sound use. For this purpose, simply ensure that the buttons are gray. The "M" button mutes the selected channel. Click all of these buttons (aside from Monitor and Main Mix) until they are all also gray. These buttons can be useful when assembling your hardware as it is good practice to mute channels when plugging or unplugging the cables to protect hardware from voltage spikes. 

Finally, set the sliders on the board initially to 0 dB. Remember that sound systems operate on decibels, so 0 dB indicates no amplification or attenuation. When the slider is at the bottom, the gain is negative infinity so it is infinitely attenuated. Because this system can operate many different vibrotactile actuators, you will want to adjust one set of gains so they are attenuated to the level where you can operate the actuator in code with amplitude between 0-1. The attenuation level is driven by the hardware limits of voltage and current to prevent overdriving your driver. This can easily be done later by coming back to the soundboard. We recommend collecting data for each type of actuator you use so that you do not need to do this gain process every time you wish to operate that type of actuator. 

A final soundboard for 8 separate driver channels is shown below. Click [here](https://github.com/mahilab/Syntacts/wiki) to return to the home page of our Syntacts wiki
[[images/mixing_final.png|height = 500px]]