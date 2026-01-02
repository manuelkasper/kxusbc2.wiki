# KXUSBC2 rev2 assembly instructions

## PCB preparation

1. Solder the three pin receptacles, taking care not to touch any of the SMD components nearby with the soldering iron (the TVS diode next to J1 will be moved in rev3).

2. Solder the metal standoffs (watch out: they are soldered on the top side!). This is easiest if you place a standoff in the hole, then pre-heat it along with the PCB area around it with hot air for 30 seconds at 200 °C. If you then touch your soldering iron against the side of the standoff, you should be able to easily apply solder around it. Make sure everything is liquid at the same time, then remove the soldering iron, and the standoff should center and lower itself into the hole on its own before the solder becomes solid again.
![pcb_top](https://github.com/user-attachments/assets/73306bdd-291f-4176-a98e-0d161c4ca7da)

3. Solder gold pins (those with the wider shoulder) to short pieces of red and white silicone wire. Then solder the wires to the E and B pads on the KXUSBC2 PCB. The wires enter the PCB on the bottom side and are soldered on the top side – make sure to trim the wires close to the board after soldering, to prevent them from shorting against the side panel. The following lengths from the PCB to the tip of the gold pin are ideal:

   * E (white): 28 mm
   * B (red): 40 mm

![IMG_6811](https://github.com/user-attachments/assets/279e27ab-97e0-4357-8ce9-0a8758460cd0)

4. Cut off the protruding “lens” of the polycarbonate light pipe with a sharp knife to get a flat surface that will sit flush against the rear of the KX2's case (unfortunately the case cutout does not match the position of the lens; I'm still looking for a better solution for rev3 [Issue #41](https://github.com/manuelkasper/kxusbc2/issues/41)). Carefully press the light pipe into the holes on the bottom side of the PCB.

5. As the clearance between the back cover and the PCB is very small, it is highly recommended to apply some insulating tape (Kapton preferred) to the area around the charger IC (U1), but not the IC itself (see photo), to prevent an accidental short-circuit to the case when installing the back cover.

![IMG_6834](https://github.com/user-attachments/assets/b8cdb695-3a98-4243-b1c2-791188abf4cf)



## Preparing the KX2

If you already have a KXIBC2 that was installed using the method used at the Elecraft factory (with pins/sockets), then you can skip this section and simply remove the KXIBC2. Otherwise, perform the following steps (see also the [KXIBC2 installation guide](https://ftp.elecraft.com/KX2/Manuals%20Downloads/E740370-B5,%20KXIBC2%20manual.pdf), as the procedure is the same):

1. Solder the long, slim gold pins to the E and B pads of the KX2 RF PCB. The E pad may be filled with solder, making this a bit difficult. Pre-heating with hot air and then using solder wick helps. I removed the RF PCB on mine to solder the pins properly on the bottom, but it can also be done in place on the top side.

![rf_pcb_jacks](https://github.com/user-attachments/assets/50ca8be9-c5ad-4dc2-b7a5-7ce7da42dbd7)


## Preparing the replacement side panel

The coating on those parts of the replacement side panel that make contact with metal parts of the KX2’s chassis should be stripped (Dremel etc.) for better grounding – like on the original side panel. Probably also a good idea to do the area around the holes for the screws that go into the KXUSBC2, as that will improve the ground connection significantly (otherwise there’s only one ground pin on the headers at the bottom). You can probably get away without it, but... 🙈

![IMG_7004](https://github.com/user-attachments/assets/bc6a49d4-2e15-49bf-a472-646d13856df1)


## Installation in KX2

1. Remove the original side panel (4 screws). Take note of the two different screw types. The longer, thinner type is used to fasten the KXUSBC2, and the shorter wider ones attach the side panel to the chassis.
2. Remove KXIBC2/KXIO2, if present.
3. Connect the E and B wires to the respective pin sockets, and cover them with the clear insulating tubing. On the E pad, this is optional, as the socket could only short to the DC jack, to which it is connected anyway.

![IMG_6836](https://github.com/user-attachments/assets/5b452fc6-c2eb-4a58-9d37-7599e36db184)

4. Plug KXUSBC2 into the pin headers (there is no socket for the second header, as it is unused, like on the KXIBC2).
5. Place the thermal pad on U1, shifted slightly to the right so as not to collide with the protrusion on the back cover (see photo). Remove the backing foil from the thermal pad before using.

![IMG_6835](https://github.com/user-attachments/assets/77d91eeb-9877-44f3-a4b2-688e7e71b661)

6. Attach the replacement side panel. For the screw next to the USB-C port, use the longer one included with the KXUSBC2 kit. Fasten all screws (do not overtighten).
7. Put a nylon washer and nut on the end of the screw next to the USB-C port, and tighten. This serves to take the load off the copper layer if a USB-C connector is pushed very hard into the socket. rev3 will have a solder pad for the standoff on the bottom as well, which, although not the way these standoffs are intended to be used, should remove the need for the washer/nut.

![IMG_6813](https://github.com/user-attachments/assets/8c4b7d69-a665-4516-8b60-1fd9f8941adb)

## Basic testing

* The KXUSBC2 will sink and source power as a DRP by default. When the battery is connected, you should be able to charge from an external USB-C source, or charge a USB-C sink, at up to 30 W (output voltages enabled: 5, 9, 12 and 15 V).
* PD capable sources/sinks should start charging almost immediately. If a non-PD source is connected (e.g. old/dumb 5 V USB adapter), charging will begin after a 5 second PD negotiation timeout. If the source or cable is QC but not PD capable, the charger IC will attempt to request 9 or 12 V through QC after a few seconds.
* Connecting a 5-15 VDC source to the KX2’s external DC jack should also trigger charging (at up to 3 A by default).
* Battery charging current is limited to 3 A by default, 12.6 V max. voltage.
* The charger IC monitors the voltage drop on VBUS between no-load and full load condition, and reduces the current if the drop is too high, so high impedance cables/connections will result in reduced current.
* Enable the “KXIBC2” option in the KX2 settings menu for RTC and VBAT display.
* The RTC should also work, set time via KX2 menu as usual. Will reset to 00:00:00 when the battery is disconnected.
* Battery voltage should be displayed in the VFO B display on the KX2 as well, usually about 0.3 V higher than the power supply voltage displayed, due to the KX2’s Schottky diode drop.
* LED behavior is described here: https://github.com/manuelkasper/kxusbc2/tree/main/firmware#led-indications


## Programming/debugging

UPDI pins are marked; they are slightly staggered so that a 1x3 header can be stuck in without soldering. It's OK to inject external 3.3 V from the programmer into the board via the header if it is otherwise unpowered. Note that the firmware will not boot in this case (LED will flash red), as the BQ25792 will be unpowered.

Debug port: runs at 115200 baud, 3.3 V levels.

Debug builds consume around 1 mA standby current, release builds around 60 µA.