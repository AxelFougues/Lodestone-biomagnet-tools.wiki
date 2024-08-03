<img src="https://cdn.shopify.com/s/files/1/0824/8672/2863/files/TYPEC.png?v=1693499153" width="400">

This is a modded [FMOUSE](https://fmouse.shop/) that produces your audio as a magnetic field over the two mouse buttons. This way you can get two-channel haptic feedback while using it. It connects over Bluetooth and routes your audio through two inductors right beneath your fingertips.
This feedback is actively amplified for significantly stronger feedback.

# 🙏 Purchase and support

See the [Lodestone and accessories catalog](https://github.com/AxelFougues/Lodestone-biomagnet-tools/wiki/Lodestone-and-accessories-catalog)

# 🚀Specifications
## Device
- Dimensions: 28 * 13 * 8 mm

- Outputs: stereo audio _(left and right)_

- Average output strength: --- mT

- All features of the original mouse : [FMOUSE](https://fmouse.shop/)

## Compatibility
The mouse can switch seamlessly between 3 connections: 2.4GHz USB A dongle and 2 Bluetooth connections (no dongle). 
The haptic feedback connects over audio Bluetooth separately.
Compatible with any PC and mobile device.

## Performance
### Frequency response
TBD.

# 🧰Do it yourself
This mod involves some precise soldering and 3D printing.
## Parts
* An FMOUSE | [Source](https://fmouse.shop/)
* A small Bluetooth audio amplifier CA-6928 | [Source example](https://www.aliexpress.com/item/1005007419804444.html?spm=a2g0o.order_list.order_list_main.11.687318020q65Bx) 
* 2* 0510 axial inductor: 1 mH | 5.9 measured Ohms |  [Source example](https://a.aliexpress.com/_EQ13SUH?fbclid=IwAR02tIoviJZ9WUd-rlaN6C-EAAL-xgilIOlSJd2cQ0GiGhhwcxOnrHpvlMw) 
* Thin wires, 0.28mm enameled copper wires for example

## Assembly
- Start by disassembling the mouse. This is made pretty easy thanks to the magnetic cover and standard screws. Unplug the battery and pull the white plastic connector off the two pins. Carefully straighten the two pins.

- On the underside of the PCB solder wires to the pads as in the pictures. This will be the power for our little Bluetooth module.

- Connect the inductors to the Bluetooth module's output with short wires (long enough to reach from the back to the front of the mouse).

- Assemble the mouse. The Bluetooth module is packed in the same space as the battery. Its power wires have to be routed down somewhere along the edge of the PCB. The inductors come in last and can be glued next to the mouse buttons. They should be as close to the fingertip as possible but not block the button's movement. Test carefully before gluing them down!

- The original battery cover won't fit both the battery and the amplifier. Use the 3D file [here](https://github.com/AxelFougues/Lodestone-biomagnet-tools/blob/main/MOUSE/3D%20Prints/BatteryCover.stl) to replace it. The print is better upside-down and will require some support for the screw holes.

**You're done **🎉 Now connect both the mouse and the audio module and try it!

# 🩺FAQ

- **What do I get with my purchase?**
The modded FMOUSE in its original packaging with its original instructions and accessories if any.

- **How strong is it?**
TBD

- **Does it make a sound?**
Nope. Even the buttons are silent.

- **Does it heat up?**
Nope.

- **Should I make it myself?**
This one takes a little bit of work but overall is not too difficult, you can find the parts online.

