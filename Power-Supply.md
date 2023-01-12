The **GTEM** board can be powered via either/both:
<ul>
 	<li>USB Interface 5V (Such as when programming)</li>
 	<li>AC into AC/DC Connector (Normal use)</li>
</ul><br>

_Photo GTEM Board under final test_

<img class="aligncenter size-large wp-image-2896" src="https://ditronix.net/wp-content/uploads/2022/12/GTEM-ESP32-ATM90E26-SDK-v1-2212-104-Under-Test-1024x733.jpg" alt="" width=50%  />

&nbsp;

**USB Power**

The USB interface (via MicroUSB), can be used to power the **GTEM** board.  This is good for flashing and testing code.  

_Note: The VBUS Diode is only used for protection, preventing any DC from external power supply input, so you can safely have both USB and AC input connected.  This is ideal for developing code or diagnostics_

&nbsp;

_Schematic Snippet_

<a href="https://ditronix.net/wp-content/uploads/2023/01/GTEM-ESP32-ATM90E26-SDK-v1-2212-105-Power-Supply-USB-Interface.jpg" target="_blank" rel="noopener"><img class="aligncenter wp-image-2955 size-full" src="https://ditronix.net/wp-content/uploads/2023/01/GTEM-ESP32-ATM90E26-SDK-v1-2212-105-Power-Supply-USB-Interface.jpg" alt="" width=100% /></a>

&nbsp;

**AC Power**

In order to make use of the ATM90E26 Energy Monitor functions, you will require to power the board via an AC power supply.

Examples of suitable <strong>Low Voltage 4 to 12V AC power supplies</strong> are <strong>bell transformers</strong> such as the <a href="https://www.tlc-direct.co.uk/Products/TCTR7.html" target="_blank" rel="noopener">TR7</a>, <a href="https://www.amazon.co.uk/Byron-7770-wired-rail-transformer/dp/B0001NQ02I/ref=sr_1_8" target="_blank" rel="noopener">Byron Din Rail</a>, or <a href="https://www.tradesparky.com/wiring-accessories/domestic-bells-and-chimes/transformers/gbrook-dat01a-transformer-812v" target="_blank" rel="noopener">DATA01A Transformer</a>.  <em>These may vary in different countries but local sourcing should be straight forward.</em>

The important point is that you <strong>must have <span style="text-decoration: underline;">AC</span> output</strong> from the power supply and <strong>not DC output</strong>!   <em>This applies when energy monitoring as it needs AC to operate.</em>

The below shows a <strong>Greenbrook DAT01A Transformer</strong> 4/8/12V (note: this was modified so I can switch 4, 8 and 12V.  Plus added a LED to show is it powered).

The <strong>default output required is 12V AC,</strong> which off load is actually around 19V AC RMS.  This is fine as the DC buck regulator can handle up-to 32V input.

The AC input from the power supply is then split on the GTEM board:
<ul>
 	<li>AC sample is fed via a potential divider (ACV_IN), into the ATM device for voltage monitoring and AC frequency detection.</li>
 	<li>The AC is fed via a diode, to produce DC (+12V). This is then fed into the DC buck regulator to derive the required 3V3 for the circuitry.</li>
 	<li>A DC sample is then taken via DCV_IN, so we can monitor the voltage into the DC SMPS regulator.</li>
</ul>

<BR>

_Photo Transformer (modified with switchable output) and GTEM under test_

<img class="aligncenter size-large wp-image-2956" src="https://ditronix.net/wp-content/uploads/2023/01/GTEM-ESP32-ATM90E26-SDK-v1-2212-104-AC-Power-Supply-Test-1024x877.jpg" alt="" width=50% />

&nbsp;

The transformer secondary has taps, so providing  4, 8 and 12V AC output.  <b>We need the 12V output, which is the outer connections.</b>

Calculation will need to be adjusted in the [Energy Setpoint Calculator]

(https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/blob/main/Datasheets%20and%20Information/Energy%20Setpoint%20Calculator%20GTEM%20Bring-Up%20Only.xlsx) **GTEM** Bring-Up Only Excel document.


&nbsp;

_Photo Greenbrook-DAT01A-AC-Bell-Transformer_

<img class="aligncenter size-large wp-image-2957" src="https://ditronix.net/wp-content/uploads/2023/01/GTEM-Greenbrook-DAT01A-AC-Bell-Transformer-1024x676.jpg" alt="" width=50%  />


