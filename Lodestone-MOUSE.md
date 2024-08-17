<img src="https://github.com/AxelFougues/Lodestone-biomagnet-tools/blob/main/MOUSE/Images/MOUSE.png" width="200">
<img src="https://github.com/AxelFougues/Lodestone-biomagnet-tools/blob/main/MOUSE/Branding%20templates/MOUSEIcon.png" height="60" align="right">

This is a modded [FMOUSE](https://fmouse.shop/) that produces your audio as a magnetic field over the two mouse buttons. This way you can get two-channel haptic feedback while using it. It connects over Bluetooth and routes your audio through two inductors right beneath your fingertips.
This feedback is actively amplified for significantly stronger feedback.

# ⚠️ Warnings & Instructions

- Prolonged use at max volume can heat up and possibly damage the inductors and their plastic brackets. Use reasonably or use the internal "volume" adjustment.

- Do **NOT** use the internal micro-USB port. Charge normaly through the mouse's USB-c port.

- To adjust max "volume" remove the magnetic lid and use the black scoll-wheel on the bottom left of the Lodestone logo.

- For information about the mouse itself and how to use it look up [FMOUSE](https://fmouse.shop/).

- For palm magnet stimulation the inductors can be installed on the back screws instead. Custom brackets might be needed. Look through [Lodestone-biomagnet-tools/MOUSE /Older prototypes [Do not use]](https://github.com/AxelFougues/Lodestone-biomagnet-tools/tree/main/MOUSE/Older%20prototypes%20%5BDo%20not%20use%5D)


# 🚀Specifications

### Device
- Dimensions: 28 * 13 * 8 mm

- Outputs: stereo audio _(left and right)_

- Amplified: Yes 2 * 5 watts

- Max "volume" adjustment for comfort and safety

- Average output strength: --- mT

- All features of the original [FMOUSE](https://fmouse.shop/). Including: RGB light with multiple modes, silent buttons, desktop button, DPI settings, 3 connections at once, magnetic lid, fully transparent case, multiple colors.

### Compatibility
The mouse can switch seamlessly between 3 connections: 2.4GHz USB A dongle and 2 Bluetooth connections (no dongle). 
The haptic feedback connects over audio Bluetooth separately.
Compatible with any PC and mobile device.

### Performance
### Frequency response
TBD.


# 🧰Do it yourself

> WIP --- Images missing
### Difficulty: ⭐⭐⭐⭐
### Price: 💸💸

### Parts
* An FMOUSE | [Source](https://fmouse.shop/)
* A small Bluetooth audio amplifier PAM8406 | [Source example](https://www.aliexpress.com/item/4001163322601.html?spm=a2g0o.detail.0.0.695e0bwP0bwPZX&mp=1) 
* 2* 0510 axial inductor: 1 mH | 4-6 measured Ohms |  [Source example](https://a.aliexpress.com/_EQ13SUH?fbclid=IwAR02tIoviJZ9WUd-rlaN6C-EAAL-xgilIOlSJd2cQ0GiGhhwcxOnrHpvlMw) 
* Thin wires, 0.28mm enameled copper wires for example

### Tools

* Screwdriver
* Soldering iron
* 3D printer

### Assembly
- Start by printing one of each STLs found in [Lodestone-biomagnet-tools/MOUSE /3D Prints](https://github.com/AxelFougues/Lodestone-biomagnet-tools/tree/main/MOUSE/3D%20Prints) so they are ready when needed. Some supports are needed and since the parts are tiny you should use the finest print quality you have.

<img src="https://github.com/AxelFougues/Lodestone-biomagnet-tools/blob/main/MOUSE/Images/3DPrints.jpg" width="400">

- Now let's prepare the Bluetooth module. Start by de-soldering and removing the jack audio port. Then short the two pads as shown in the picture below.

- Using a small hand file or a dremel, file down the rectangular groove under the jack port into a nice 6mm diameter semi-circle. No functional traces run through that space so be gentle and everything should be fine.

- Let's move on to the mouse. Disassemble the mouse completely. This is made easy thanks to the magnetic cover and standard screws. Unplug the battery. Discard the rectangular battery cover and the little magnet that's under it, we won't need these.

- On the underside of the PCB solder wires to the pads as in the picture below. This will be the power for our little Bluetooth module.

- These power wires will run around the PCB and back on top of it. Put the PCB back in place and the plastic part that has the cover magnets.

- Put the battery back in place and on top of it place the Bluetooth module upside-down with the speaker and power through-holes towards the front of the mouse.

- Solder the power wires from earlier to the Bluetooth module. The one from the switch is the positive.

- Solder wire to the speaker outputs. Install the inductors in the front using the little 3D-printed brackets and route the speaker outputs to them (Careful! With the board upside-down left and right are reversed!). Space is tight under the buttons so make sure to cut the leads as short as possible and test-fit constantly to see if the buttons are obstructed.

- Make sure your solder spots don't stick out too much and place the battery cover over the Bluetooth module. The bottom screw slot should fit snuggly into the semi-circle we filed in the module. Screw it down.

- Assemble the mouse.

You're done 🎉 Now connect both the mouse and the audio module and try it!

# 🩺FAQ

- **What do I get with my purchase?**
The modded FMOUSE in its original packaging with its original instructions and accessories if any.

- **How strong is it?**
 The Bluetooth module inside has "5-watt" amplification, pushing the inductors to their very limit. 

- **Does it make a sound?**
A little bit at full volume. Everything is done to minimize that but those inductors do shake a lot and end up turning anything into a speaker if you let them.

- **Does it heat up?**
Prolonged use at max volume can heat up and possibly damage the inductors and their plastic brackets. Use reasonably or use the internal "volume" adjustment.

- **Should I make it myself?**
This one takes a little bit of work and skill so don't start your DIY career with this. You can find all the parts online.

