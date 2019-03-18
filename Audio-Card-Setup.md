This page is designed to help step new users through the setup of an audio card with a digital soundboard. We used the MOTU [UltraLite-mk4 ](http://motu.com/products/proaudio/ultralite-mk4) because we can take advantage of the 64 computer I/O channels and the 10 analog out ports to run 10 different channels of tactors. This system is designed to operate sound equipment, so the interface uses "large console style mixing" which can be confusing for anybody unfamiliar with it. Thus, this information should be sufficient to configure the soundboard to operate with TFX. 

## Software
You will need the software compatible with your hardware. The software needed for MOTU devices is called MOTU Pro Audio and is available [here .](http://motu.com/proaudio/index.html) Download and install the software before plugging in your hardware.

## MOTU Discovery
In order for your computer to find the hardware, first plug it in to power and USB. Turn on the device by holding the "Main Vol" button on the front of the console. It will take a few minutes to boot and then for the computer to recognize the device. Open MOTU Discovery on your computer and wait for the device to appear. This is how you can verify the computer has recognized the hardware properly. 

## Pro Audio Control
Once the computer has recognized the device, you can now start configuring it to do what you need. The "soundboard" is located onboard the hardware, so once you set it up it will remain the same between uses and computers, and you will also need to access it through a web browser. You can either press the "Open Pro Audio Control" button in MOTU Discovery or type "localhost:1280" into your browser search bar. 

These instructions assume this is the first time you have configured this piece of hardware. If you have changed settings before, it is highly recommended that you scroll to the bottom of the device page and preform a factory reset. This is what you will see when you open Pro Audio properly for the first time. 
[[images/quick_setup.png|height = 500px]]

You can change these now or later. When you are happy, click OK.
Now you will see the device page as shown below. 

[[images/PAC_home.png|height = 500px]]

Begin inside the red square and set:
1. Sample Rate = 44100
2. Host Buffer Size = 256 samples
3. Host Safety Offset = 256 samples

Now proceed to the "Mixing" page found on the left sidebar. It will initially look like:

[[images/mixing_init.png|height = 500px]

Inside the red box, start under controls. The only option you need is "Aux Sends". Under Mixer Inputs, you will need to have "From Computer 1-2" and "Analog 1" thru "Analog 6" selected. If you need more channels it is possible to use other input channels and attach them to other computer channels and this will be explained later. Under Mixer Outputs, select "Aux 1-2", "Aux 3-4", "Aux 5-6", and "Aux 7-8". This gives you 8 output channels as well, again you can do more on this device if needed. Now your screen should look like:

[[images/mixing_2.png|height = 500px]

