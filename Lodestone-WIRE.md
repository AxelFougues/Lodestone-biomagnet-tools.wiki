<img src="https://github.com/AxelFougues/Lodestone-biomagnet-tools/blob/main/WIRE/Images/WIRE.png" width="200">
<img src="https://github.com/AxelFougues/Lodestone-biomagnet-tools/blob/main/WIRE/Branding%20Templates/WIREIcon.png" height="60" align="right">

This is a modular Lodestone for low-latency, real-time, and wearable applications. This one is destined for tinkerers and modders who want to explore more advanced applications.
While it can be used for anything the other Lodestones do, it was made for demonstrating my [biomagnet hand-tracking-based feedback engine](https://github.com/AxelFougues/Biomagnet-Leap-Motion-Haptic-Engine). It provides amplification for one or two channels onto which inductors like my [Lodestone Wired Rings](https://github.com/AxelFougues/Lodestone-biomagnet-tools/wiki/Wired-Rings) can be plugged in. It is powered by USB type C but could accommodate a battery. It's worn like a watch around the wrist so it doesn't impede visual hand tracking and touch interactions.

# ⚠️ Warnings & Instructions

- Use at high volume will heat up and burn the inductors and their plastic brackets. Adjust your volume carefully before use!

- Use the two white dials on the front of the device to adjust the amplification volume for the left and right channels.

# 🚀Specifications

### Device
- Dimensions: 66 * 35 * 12 mm

- Outputs: stereo audio _(left and right)_

- Amplified: Yes 2 * 5 watts

- Max "volume" adjustment for comfort and safety

- Average output strength: --- mT

- USB type C power input

- 3.5 audio jack input

### Compatibility
Audio input: Any 3.5 jack audio cable with three contacts (tip - left, center - ground, base - right).
Power: Any USB charger, port, or power bank, 2A recommended.
Output: 2 standard, adjacent 0.1" pin headers per channel. Compatible with the [Wired Rings](https://github.com/AxelFougues/Lodestone-biomagnet-tools/wiki/Wired-Rings).

### Performance
### Frequency response
TBD.


# 🧰Do it yourself

### Difficulty: ⭐⭐⭐
### Price: 💸

### Parts
* PAM8406 non-Bluetooth amplifier module with two volume dials | [Source example](https://www.aliexpress.com/item/1005006870633394.html?spm=a2g0o.order_list.order_list_main.26.3c7918023tFJdB)
* 3.5 jack female stereo connector | [Source example](https://www.aliexpress.com/item/4000640677390.html?spm=a2g0o.order_list.order_list_main.16.3c7918023tFJdB) 
* 5V 2A Type-C USB Boost Converter charging module | [Source example](https://www.aliexpress.com/item/1005001798454949.html?spm=a2g0o.order_list.order_list_main.155.3c7918023tFJdB) 
* Thin wires, ideally red and black to avoid confusion
* 4 x 3mm * 10mm screws
* 3D printed case

### Tools

* Screwdriver
* Soldering iron
* 3D printer

### Assembly

- Start by de-soldering the right and left input pins from the amplifier board. Then solder the Jack connector to the amplifier by bending the ground strip and sloting it onto the amplifier's ground pin as in the picture below.

<img src="https://github.com/AxelFougues/Lodestone-biomagnet-tools/blob/main/WIRE/Images/SolderedAudioJack.jpg" height="200">


- Trim the input ground pin above the solder.

<img src="https://github.com/AxelFougues/Lodestone-biomagnet-tools/blob/main/WIRE/Images/TrimmedGroundPin.jpg" height="200">

- De-solder the amplifier's power pins.

<img src="https://github.com/AxelFougues/Lodestone-biomagnet-tools/blob/main/WIRE/Images/TrimmedPowerPins.jpg" height="200">

- Solder wires from the power modules 5V output to the amplifier's power input.

<img src="https://github.com/AxelFougues/Lodestone-biomagnet-tools/blob/main/WIRE/Images/PowerWires.jpg" height="200">

- Printing one of each (non-optional) STLs found in [Lodestone-biomagnet-tools/WIRE/3D Prints](https://github.com/AxelFougues/Lodestone-biomagnet-tools/tree/main/WIRE/3D%20Prints) so they are ready when needed. No supports are needed for PLA. Place your assembly in the "Body" part.

<img src="https://github.com/AxelFougues/Lodestone-biomagnet-tools/blob/main/WIRE/Images/OpenWIRE.jpg" height="200">

- Close it up and use 4 screws in the 3mm holes at each corner.

<img src="https://github.com/AxelFougues/Lodestone-biomagnet-tools/blob/main/WIRE/Images/ClosedWIRE.jpg" height="200">

You're done 🎉 Now plug everything in and try it!

# 🩺FAQ

- **What do I get with my purchase?**
The assembled WIRE and two rings with the appropriate connectors and 26cm wire. USB and audio cables not included.

- **How strong is it?**
Way too strong, in fact, you should adjust your volume carefully if you are using small inductors like the rings or you could easily melt them. 

- **Does it make a sound?**
Nope.

- **Does it heat up?**
Not significantly.

- **Should I make it myself?**
This one takes a little bit of work and skill so don't start your DIY career with this. You can find all the parts online.

