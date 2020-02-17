A digital audio device connects to your computer and outputs a certain number of channels that can be used to drive vibration motors. The cost of these devices is directly related to the number of channels they can control. It is important to note that each motor needs a mono analog output channel. Many of these devices will come with other types of channels that will not run vibration motors. We will run through different devices with different numbers of channels so you can choose the appropriate device for your needs.

### 2 Channels

The standard headphone output on most computers is able to control two channels. The Syntacts Amplifier v3.1 can directly connect to the jack. The drivers for this hardware are already installed on your computer and ready to be used with Syntacts. Note that on Windows OS, Realtek ASIO has caused issues with Syntacts though the hardware works fine with different drivers. 

### 8 Channels

We have used two different devices to control eight channels. In order to get 8 channels, these are 7.1-channel surround sound devices. For laptop computers, we have used the [ASUS Xonar U7 MKII 7.1 USB](https://www.asus.com/us/Sound-Cards/Xonar-U7-MKII/). On a desktop computer that has an available PCIe slot, we used [ASUS Xonar AE](https://www.asus.com/us/Sound-Cards/Xonar-AE/). Both of these devices are compatible with ASIO to take advantage of the ultra-low latency capabilities of Syntacts.

### 10 Channels

To gain a couple more channels, we moved from standard devices to a professional audio device, the [MOTU UltraLite mk4](https://motu.com/products/proaudio/ultralite-mk4). Note that this device has more more capability than necessary for driving vibration motors, because analog outputs are the only channels that can be used. This and the below devices can be difficult to setup at first, so we included basic instructions to assist with [setup](https://github.com/mahilab/Syntacts/wiki/Professional-Audio-Device-Setup).

### 24+ Channels

For large vibrotatile arrays, we have used the [MOTU 24Ao](https://motu.com/products/avb/24ai-24ao), which is a 24 channel analog output device. This can be expanded by connecting multiple devices together through a [MOTU AVB Switch](https://motu.com/products/avb/avb-switch) to control even larger arrays of vibration motors. 

Each of these devices outputs a low power analog signal that needs to be amplified through the [Syntacts Amplifier]().