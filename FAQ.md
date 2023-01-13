**This Wiki with a working _living_ document and will evolve as questions are asked, in order to hopefully help others.**

***

**Which way should the current clamp be clipped on the Live tail?**

The Arrow on the CT Clamp face typically should be the direction of current flow.  So the arrow facing the load or consumer unit.

However, sometimes the wiring from the clamp maybe connected the wrong way to the plug, so simply reversing the clamp should fix it.  If you have just wires from the CT Clamp, you could simply swap the clamp wires over to do the same thing.

***

**The Active Power displays Negative?**

Example: Active power  (Pmean 0x4A): -185.00 W

This could be caused when the secondary AC output from the transformer to the GTEM, is the wrong way round.  It is because the AC sinewave from the transformer is 180&deg; out, so also out of phase with the CT Clamp.  Simply swap the AC input and the problem should be resolved.

***

**I already have a 9V AC supply -- can I use that?**

The 9V AC supply will be fine.  Off load it is probably be around 12-13V RMS, which is OK.  

The GTEM board will work as low as 4V RMS but that’s an extreme – not the ideal!.   

You will need to alter with the UGain value in the formula found in the Excel sheet.  The test code in GitHub will at least work in order to prove the concept, even if it’s the wrong measurements that are displayed.  

***

**Can I safely leave the USB cable connected to the GTEM, whilst powering the board from the AC transformer?**

Absolutely not a problem.  You can have both safely connected.  This is also good for debugging and tweaking the register values.

***

**My CT Clamp is a different ratio than the YHDC SCT-013-000, will it still work?**

The clamp will still work, although depending on the clamp voltage output for a given current, you may need to adjust the formulas or gain.

As the output voltage derived from the CT Clamp is proportional to the Burden resistor value (on GTEM it is 12 Ohms ±1%), based on the amount of current flowing through it, you may need to check to see if the clamp has a built in Burden resistor - using an ohm (resistance), meter.

Typically, the YHDC SCT-013-000 is around 100 ohms @ 1:2000 turns ratio, open circuit.  It can produce 50mA for 100A current flow = approximately into 12R Burden = 600mV (which is the maximum for the ATM90E26 VP Input).  This means the Burden resistance would ideally be around 10 to 12 Ohms maximum. 

An online calculator which may assist can be found: [Burden Calculator](https://www.electrical4u.net/calculator/what-is-ct-burden-resistor-burden-resistor-calculator/)

If your CT is in free air, has lower resistance open circuit, say 10-20 ohms across the terminals, then it is possible it has a built in Burden resistor.

You may then need to open (disable), the Burden solder link on the GTEM board bottom, or you may overload the current sensor as the CT Burden resistor would effectively be in parallel with the GTEM Burden and not get the desired output and lead to saturation.

***






