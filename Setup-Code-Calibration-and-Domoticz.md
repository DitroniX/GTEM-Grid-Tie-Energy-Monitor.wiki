**GTEM-1_Test_ATM90E26_Basic_Calibration-Domoticz (Visual Studio Code - Platform IO)**

This is available for Visual Studio Code download on via [GTEM-1_Test_ATM90E26_Basic_Calibration-Domoticz](https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/tree/main/Code/GTEM-1_Test_ATM90E26_Basic_Calibration) 

A simplified version for Arduino IDE can be downloaded via [GTEM-1_Test_ATM90E26_Basic_Calibration](https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/tree/main/Code/GTEM-1_Test_ATM90E26_Basic_Calibration)

***

**This code will:**

<ol>
 	<li dir="auto">Configure the GTEM board and Test the ATM90E26 Energy Monitor.</li>
 	<li dir="auto">Calibrate the ATM90E26, where needed (Based on Energy Setpoint Calculator GTEM Bring-Up Only.xlsx)</li>
 	<li dir="auto">Provide a Register Status and Diagnostic Report (See _Example Report.txt)</li>
 	<li dir="auto">Update the values to Domoticz (only when EnableDomoticz flag set)</li>
</ol>
<p dir="auto"><strong>Board Hardware Test:</strong></p>

<ul dir="auto">
 	<li>Download Code (<a href="https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/archive/refs/heads/main.zip">https://github.com/DitroniX/GTEM-Grid-Tie-Energy-Monitor/archive/refs/heads/main.zip</a>)</li>
 	<li>Open unzipped folder (GTEM-1_Test_ATM90E26_Basic_Calibration-Domoticz), in Visual Studio Code | Platform IO</li>
 	<li>Connect the GTEM board USB. The <strong>platformio.ini</strong> settings should auto select the right board ('Wemos D1 MINI ESP32'and auto detect the correct comm port.
<ul dir="auto">
 	<li>Compile / Upload</li>
 	<li>Open the Serial Monitor</li>
</ul>
</li>
 	<li>Press 'Reset' on the GTEM Board. Upon boot, you should see the Diagnostic Page appear in the serial monitor and values shown. Press board reset to refresh.
<ul dir="auto">
 	<li>Example Line Voltage (Urms 0x49): 0.01 V</li>
 	<li>Example Line Current (Irms 0x48): 0.01 A</li>
 	<li>Example Line Frequency (Freq 0x4C): 102.31 Hz</li>
</ul>
</li>
 	<li>Connect 12V AC to the GTEM board AC/DC In terminals. (It does not matter which way round the wires go).</li>
 	<li>Press 'Reset' on the GTEM Board. Upon boot, you should see the Line Voltage increase to around your mains voltage.
<ul dir="auto">
 	<li>Example Line Voltage (Urms 0x49): 247.47 V</li>
 	<li>Example Line Current (Irms 0x48): 0.01 A</li>
 	<li>Example Line Frequency (Freq 0x4C): 49.99 Hz</li>
</ul>
</li>
 	<li>Connect a CT Clamp onto the Live Tail or test mains cable. Upon boot, you should see the Line Current update to reflect approximate current
<ul dir="auto">
 	<li>Example Line Voltage (Urms 0x49): 247.47 V</li>
 	<li>Example Line Current (Irms 0x48): 1.63A</li>
 	<li>Example Line Frequency (Freq 0x4C): 49.99 Hz</li>
</ul>
</li>
</ul>
<p dir="auto"><strong>Calibrate</strong></p>
<p dir="auto">Now the above is proven to work, you may wish to calibrate further. To do this open the Excel spreadsheet and update the values in pink (Input Cell), as needed.</p>

<ul dir="auto">
 	<li>Note, changes to any values, which is then recalculated in Excel, will result in a change of the register hex value in Yellow. Example Ugain.</li>
</ul>
<p dir="auto">The below area of code is the main defaults which could be changed:</p>

<div class="snippet-clipboard-content notranslate position-relative overflow-auto">
<pre class="notranslate"><code>  // Calibration Defaults
  ATM90E26_SPI::ATM90E26_SPI(int pin) 
{
  _cs = pin;
  _lgain = 0x1D39; // Use XLS to calculate these values. Examples: 0x1D39;
  _ugain = 0xA07E; // Use XLS to calculate these values. Examples: 0xA07E; 0x7AF3; 0xD464;  0xA028;
  _igain = 0x2F6E; // Use XLS to calculate these values. Examples: 0x2F6E; 0x6E49;  0x7DFB; 0x7A13;
  _crc1 = 0xAE70;  // Important! Run this application, then take auto calculated values and update here
  _crc2 = 0xDA60;  // Important! Run this application, then take auto calculated values and update here
}
</code></pre>
</div>
<p dir="auto"><strong>Update Registers</strong></p>
<p dir="auto">Should you wish to update any register values, you may do so in file <strong>GTEM-1_Defaults.h</strong>. // Calibration Defaults or // Register Defaults</p>

<ul dir="auto">
 	<li>
<p dir="auto">Note, register values changes will require an update of the CRC1 or CRC2.</p>

<ul dir="auto">
 	<li>By updating the firmware and rebooting, you may be prompted to update CRC1 or CRC2 with new values</li>
 	<li>Example: Checksum Status (CS1 0x2C): 0xAE71 *ERROR: Please update _crc1 to ATM Calculated CRC: 0xAE70</li>
</ul>
</li>
 	<li>
<p dir="auto">Take note of the CRC1 or CRC2 values (copy) and update (paste) the defaults values as needed. Example of defaults.</p>

<div class="snippet-clipboard-content notranslate position-relative overflow-auto">
<pre class="notranslate"><code> - // Calibration Defaults
 - _crc1 = 0xAE70;
 - _crc2 = 0xDA60;
</code></pre>
</div></li>
 	<li>
<p dir="auto">Rebuild the code, upload and upon reboot, you should NOT see any CRC errors displayed.</p>
</li>
</ul>
<p dir="auto"><strong>Important, you MUST update/correct the CRC otherwise the register values returned maybe erroneous.</strong></p>
<p dir="auto"><strong>Enabling Domoticz</strong></p>
<p dir="auto">Now you are at a stage to enable publishing to Domoticz.</p>
<p dir="auto">Stages are:</p>

<ul dir="auto">
 	<li><strong>Domoticz</strong>
<ul dir="auto">
 	<li>Domoticz &gt; Setup &gt; Hardware - Create three virtual sensors (name these as you wish)
<ul dir="auto">
 	<li>LineVoltage ~ Sensor Type = Voltage</li>
 	<li>LineCurrent ~ Sensor Type = Ampere (1 Phase)</li>
 	<li>ActivePower ~ Sensor Type = Useage</li>
</ul>
</li>
</ul>
</li>
 	<li><strong>Domoticz.h</strong>
<ul dir="auto">
 	<li>
<p dir="auto">WiFi - enter your routers WiFI ssid and password</p>

<div class="snippet-clipboard-content notranslate position-relative overflow-auto">
<pre class="notranslate"><code>  // WiFi.  Setup with your Wireless Information.
  const char *ssid = "xxx";     // network SSID - Case Sensitive
  const char *password = "xxx"; // network password - Case Sensitive
</code></pre>
</div></li>
 	<li>
<p dir="auto">Domoticz - enter domoticz_server IP (Leave port at default 8080)</p>

<div class="snippet-clipboard-content notranslate position-relative overflow-auto">
<pre class="notranslate"><code>  // Domoticz Server info.  Setup with your Domoticz IP and Port
  const char *domoticz_server = "0.0.0.0"; // IP Address
  int port = 8080;                               // Domoticz port`
</code></pre>
</div></li>
 	<li>
<p dir="auto">Domoticz Devices Indexes - Update</p>

<div class="snippet-clipboard-content notranslate position-relative overflow-auto">
<pre class="notranslate"><code>   // Set these values to the Domoticz Devices Indexes (IDX).  If Zero, then entry is ignored. Device needs to be created in Domoticz.
   int LineVoltage = 0;   // Urms - Line Voltage RMS
   int LineCurrent = 0;   // Irms - Line Current RMS
   int ActivePower = 0;   // Pmean - Line Mean Active Power
   int LineFrequency = 0;  // Freq - Line Voltage Frequency
   int ImportEnergy = 0;   // APenergy - Forward Active Energy
   int ExportEnergy = 0;   // ANenergy - Reverse Active Energy
   int PowerFactor = 0;    // PowerF - Line Power Factor
   int DCVoltage = 0;      // PCB DC Input (Derived from AC)
   int PCBTemperature = 0; // PCB NTC- 
</code></pre>
</div>
<ul dir="auto">
 	<li>LineVoltage = Index (found in Domoticz &gt; Setup &gt; Devices)</li>
 	<li>LineCurrent = Index (found in Domoticz &gt; Setup &gt; Devices)</li>
 	<li>ActivePower = Index (found in Domoticz &gt; Setup &gt; Devices)</li>
</ul>
</li>
</ul>
</li>
 	<li><strong>main.cpp</strong> - // Constants &gt; EnableDomoticz = true;`
<ul dir="auto">
 	<li>Rebuild the code, upload and upon reboot you should start to publish</li>
 	<li>The code will now loop and fresh Domoticz, based on the LoopDelay value (Default 1 Second)</li>
</ul>
</li>
</ul>
<p dir="auto"><strong>Thanks to Tisham Dhar, whatnick, for the teams excellent work and providing code extracts, calculations and Energy Setpoint Calculator Excel example.</strong></p>
&nbsp;

