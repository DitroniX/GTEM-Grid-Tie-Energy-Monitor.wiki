The <strong>GTEM, </strong>Grid Tie Energy Monitor board, has been designed to be flexible and whilst providing Energy Monitoring functionality, it also has other options for experimenting.

&nbsp;

<img class="aligncenter size-large wp-image-3042" src="https://ditronix.net/wp-content/uploads/2023/01/GTEM-ESP32-ATM90E26-Enery-Monitor-Connections-1024x701.jpg" alt="" width="760" height="520" />

<a href="https://ditronix.net/wp-content/uploads/2023/01/YHDC-SCT-013-100A-50mA.jpg"><img class="aligncenter size-medium wp-image-3112" src="https://ditronix.net/wp-content/uploads/2023/01/YHDC-SCT-013-100A-50mA-300x250.jpg" alt="" width="300" height="250" /></a>

&nbsp;
<ul>
 	<li><strong>AC Input</strong>
<ul>
 	<li>Power safely derived from a SELV / Wall AC/AC Power Supply</li>
 	<li>Provides AC waveform reference for accurate Real Power measurements</li>
 	<li>Connect ideally 12V AC (can be slightly lower), to the AC/DC In terminals. (It does not matter which way round the wires go).</li>
 	<li>DC will power the board but not provide ATM functionality such as AC Voltage or Mains Frequency</li>
 	<li>The AC will then flow into a half-wave rectifier and to a 3V3 SMPS.</li>
</ul>
</li>
 	<li><strong>I2 Input</strong>
<ul>
 	<li>120uV to 600mV RMS <em>(When Gain is 1)</em></li>
 	<li>This is generally normally unused.</li>
</ul>
</li>
 	<li><strong>CT Clamp</strong>
<ul>
 	<li>Typically a YHDC SCT-013 100A/50mA Current Transformer
<ul>
 	<li>These current transformers can measure current up to 100A</li>
 	<li>Can fit around cables that are 13mm in diameter</li>
 	<li>They have 3.5mm jacks which plug directly into the GTEM</li>
 	<li>A TVS diode is generally built in for safety, and to prevent open circuiting</li>
 	<li>These output 50mA when reading 100A RMS</li>
</ul>
</li>
 	<li>Connection is a 3-Pole 3.5mm Socket
<ul>
 	<li>Centre ring not used.</li>
</ul>
</li>
</ul>
</li>
 	<li><strong>User GPIO</strong>
<ul>
 	<li>GPIO 12 - Input or Output
<ul>
 	<li>Note: Must be LOW at ESP Boot</li>
</ul>
</li>
 	<li>GPIO 14 - Input or Output</li>
</ul>
</li>
 	<li><strong>OPTO Input</strong>
<ul>
 	<li>GPIO33 - Input or Output
<ul>
 	<li>Example devices 3DU5C, TSL257 or GL5528</li>
</ul>
</li>
 	<li>Could be used for monitoring Meter Pulses</li>
</ul>
</li>
 	<li><strong>USB</strong>
<ul>
 	<li>Micro USB Connector</li>
 	<li>GTEM board is WeMos D1 Mini flashing compatible
<ul>
 	<li>Set the BOARD to ESP32, 'WEMOS D1 MINI ESP32' DEV Module (or similar).</li>
</ul>
</li>
 	<li>You can also set the BAUD rate to 921600 to speed up flashing</li>
</ul>
</li>
 	<li><strong>I2C/OLED</strong>
<ul>
 	<li>I2C Expansion</li>
 	<li>Standard OLED connections
<ul>
 	<li>Ground / 3V3 / SCL / SDA</li>
</ul>
</li>
</ul>
</li>
</ul>
&nbsp;
