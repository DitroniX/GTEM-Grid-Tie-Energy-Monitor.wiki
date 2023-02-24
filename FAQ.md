**This Wiki is a working _living_ document and will evolve as questions are asked, in order to hopefully help others.**

***

**How can I use the IPEM ATM90E32 forth CT input, as the ATM device only has three inputs?**

The IPEM board has been carefully designed to be as flexible as possible.  This includes the ability to keep the forth CT input, by mapping it to an ESP32 ADC port.

Whilst the forth CT is not as accurate as the three going to the ATM90E32, it should be fine for general monitoring of mains current.

Should you wish to have four accurate current monitoring capability, then you will ideally need to choose the IPEM ATM90E36 variant.

***

**Do I need to use a separate power supply for powering that IPEM board and measuring AC voltage?**

Using a solder jumper on the bottom of the IPEM board, you can configure the AC power input (from a 8-12V AC RMS Transformer), to also be used for sampling AC voltages.

***

**I would like to measure different mains currents, such as inverter output, mains input and generator output.  Can I do this?**

Indeed, you can use the three main inputs, as you describe.  You can also use either a single mains voltage source, or separate out using three mains transformers, one on each circuit.

***

**How many mains voltages can I measure?**

The IPEM board has THREE AC Voltage inputs.  you can tie all these together, or separate out, to have up to three separate inputs.  

Note that each separate input will require a mains isolation transformer.  One of which can also power the IPEM board.

***

**Which way should the current clamp be clipped on the Live tail?**

The Arrow on the CT Clamp face typically should be the direction of current flow.  So the arrow facing the load or consumer unit.

However, sometimes the wiring from the clamp maybe connected the wrong way to the plug, so simply reversing the clamp should fix it.  If you have just wires from the CT Clamp, you could simply swap the clamp wires over to do the same thing.

***

**I already have a 9V AC supply -- can I use that?**

The 9V AC supply will be fine.  Off load it is probably be around 12-13V AC RMS, which is OK.  

The IPEM board will work as low as 4V RMS but that’s an extreme – not the ideal!.   The ideal range is 8 to 12V AC RMS, this naturally would increase for the 12V output, up to around 19V AC RMS off-load - which is OK.

Test code in GitHub will at least work in order to prove the concept, even if it’s the wrong measurements that are displayed.  You can then adjust register values as needed.

***

**Can I safely leave the USB cable connected to the IPEM, whilst powering the board from the AC transformer?**

Absolutely not a problem.  You can have both safely connected.  This is also good for debugging and tweaking the register values.

***

**Can I use a Current Shunt, rather than a Current Clamp?**

You certainly could in theory add extra circuitry BUT this would _REMOVE Mains Isolation_ to the IPEM board  - _which is NOT safe_!  

Would recommend ONLY using Current Clamp(s), so you have a _physical safety barrier_ to High Voltage Mains.

***

**I would like to measure different mains currents, such as inverter output, mains input and generator output.  Can I do this?**

Indeed, you can use the three main inputs, as you describe.  You can also use either a single mains voltage source, or separate out using three mains transformers, on each circuit.

***

**Can I configure the ATM90E36 DMA mode in order to obtain additional data?**

Two options are available in the IPEM configuration for this.

- DMA solder jumper - which will force the board into the DMA mode.
- Auto DMA solder jumper, which allows the ESP32 to control the DMA mode, via GP12.

By default DMA control and Auto DMA mode. is disabled.  However, you can easily change the solder jumpers as needed.

***

**Would like to use the board on ESPHome, do you have an example code for this?**

Some sample code is available on ESPHome website for the ATM90E32.  This should work and certainly worth a try - feedback welcomed!.  

As the IPEM project evolves, we will see the code samples increasing on the IPEM Github.

[https://esphome.io/components/sensor/atm90e32.html](https://esphome.io/components/sensor/atm90e32.html)


