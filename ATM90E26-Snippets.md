The <strong>ATMEL M90E26</strong> is a high-performance wide-span energy metering chip. The design includes ADC and DSP technologies to ensure the chip’s long-term stability over variations in grid and ambient environmental conditions.
<ul>
 	<li><strong>Power Requirements</strong>
<ul>
 	<li>DC 3.3V ~ 6mA</li>
</ul>
</li>
 	<li><strong>Clock</strong>
<ul>
 	<li>8.192 MHz - External Crystal</li>
</ul>
</li>
 	<li><strong>Interfaces</strong>
<ul>
 	<li><strong>SPI</strong> (Full Duplex, Synchronous Channel - 3 or 4 wire)
<ul>
 	<li>3 Wire. /CS Low</li>
 	<li>4 Wire. /CS High to Low on each read/write</li>
 	<li>Connected to GTEM ESP32 <em>(GPIO 5/18/19/23)</em></li>
</ul>
</li>
 	<li><strong>UART</strong> (2400 or 9600 Baud)
<ul>
 	<li>Connected to GTEM ESP32 UART2 <em>(GPIO 16/17)</em></li>
</ul>
</li>
</ul>
</li>
 	<li><strong>Input Voltage Ranges</strong>
<ul>
 	<li><strong>I1</strong> = 120uV to 600mV RMS <em>[When Gain is 1, or 5uV to 25mV RMS When Gain is 24] (GTEM connects to CT Clamp jack socket)</em></li>
 	<li><strong>I2</strong> = 120uV to 600mV RMS <em>(GTEM Not used but goes to header)</em></li>
 	<li><strong>VP</strong> = 120uV to 600mV RMS (GTEM connects to _ACV_IN_ AC Input via potential divider)</li>
 	<li><strong>VN</strong> = 120uV to 600mV RMS (GTEM Not used)</li>
</ul>
</li>
 	<li><strong>ADC Resolution</strong>
<ul>
 	<li>16 bit</li>
</ul>
</li>
 	<li><strong>Accuracy</strong>
<ul>
 	<li>Will vary slightly from board to board and setup to setup.  Depends on:
<ul>
 	<li><strong>ATM90E26</strong>
<ul>
 	<li>Accuracy of 0.1% for active energy and 0.2% for reactive energy over a dynamic
range of 5000:1, is quoted</li>
 	<li>Electrical parameters measurement: less than ±0.5% fiducial error for Vrms, Irms,
mean active/ reactive/ apparent power, frequency, power factor and phase angle</li>
 	<li>Phase angle calibration- phase shift</li>
 	<li>In calibration, the only practical method is to adjust for unity power factor with a pure resistive load
<ul>
 	<li>i.e. No reactive components at all - so no motors and no electronic switch modes etc</li>
 	<li>The reactive power from the M90E26, if there are no phase errors, should read as 0.
<ul>
 	<li>Reactive power can be considered wasted energy</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
 	<li><strong>CT Clamp</strong>
<ul>
 	<li>Used to measure AC current.</li>
 	<li>Standard current transformer clamps to sample current, will vary in output slightly
<ul>
 	<li>Even if moving the CT in different positions of a live cable</li>
</ul>
</li>
 	<li>Not ideal for low current loads</li>
 	<li>On a meter mA range, used to measure the secondary current, the accuracy up to ±(1.5%
+ 5 digits), or between 2.4% and 3.2% depending on the reading.</li>
 	<li>Potential slight phase shift, which may vary depending on current amplitude</li>
 	<li>Low RMS voltages (mV), which can get influenced by noise, at low currents</li>
</ul>
</li>
 	<li><strong>AC (Isolation) Transformer</strong>
<ul>
 	<li>Provides AC waveform reference for accurate Real Power measurements</li>
 	<li>Used to measure AC Voltage</li>
 	<li>Differs from manufacturer to manufacturer</li>
 	<li>Need to ensure transformer does not go into saturation
<ul>
 	<li>Example flattening seen at the sine waveform peaks</li>
</ul>
</li>
 	<li>Select transformers with cleaner sinewaves</li>
 	<li>If a scope if available, check the ZX (Zero Crossing), output</li>
 	<li>Potential slight phase shift</li>
</ul>
</li>
 	<li><strong>Resistance</strong>
<ul>
 	<li>Accuracy of the connected circuit resistors. e.g. Burden Resistor and potential dividers.</li>
 	<li>Resistors are typically of 1% tolerance.</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
 	<li><strong>Outputs</strong>
<ul>
 	<li><strong>CF1</strong> Active Energy Pulses (Normally Low)
<ul>
 	<li>Can be used for calibration</li>
 	<li>Reading the RevP/RevQ bit of EnStatus register 0x46</li>
 	<li>Connected to Green LED on GTEM and ESP32 GPIO 34</li>
</ul>
</li>
 	<li><strong>CF2</strong> Re-Active Energy Pulses (Normally Low)
<ul>
 	<li>Can be used for calibration</li>
 	<li>Reading the RevP/RevQ bit of EnStatus register 0x46</li>
 	<li>Connected to:
<ul>
 	<li>Amber LED on GTEM</li>
 	<li>GTEM ESP32 GPIO 35</li>
</ul>
</li>
</ul>
</li>
 	<li><strong>IRQ</strong> Monitors System Status (Normally Low)
<ul>
 	<li>Examples, goes High upon
<ul>
 	<li>Metering / measurement parameter errors</li>
 	<li>Active/reactive energy direction changes</li>
 	<li>Voltage Sag</li>
 	<li>Metering Line Change in Anti-Tamper Mode</li>
</ul>
</li>
 	<li>Max 5mA Load</li>
 	<li>Can be acquired via System Status register 0x01</li>
 	<li>Connected to GTEM ESP32 GPIO 13</li>
</ul>
</li>
 	<li><strong>WO</strong> Warning Out (Normally Low)
<ul>
 	<li>High when Voltage Sag detected via SagWo, register 0x02</li>
 	<li>Fatal Error</li>
 	<li>Max 5mA Load</li>
 	<li>Connected to GTEM ESP32 GPIO 27</li>
</ul>
</li>
 	<li><strong>ZX</strong> Zero Crossing
<ul>
 	<li>5ms High Level when voltage crosses zero</li>
 	<li>Programmable</li>
 	<li>Max 5mA Load</li>
 	<li>Connected to GTEM ESP32 GPIO 32</li>
</ul>
</li>
</ul>
</li>
 	<li><strong>Inputs</strong>
<ul>
 	<li><strong>CS</strong>
<ul>
 	<li>Active Low</li>
</ul>
</li>
 	<li><strong>I1</strong> (P/N)
<ul>
 	<li>Current Transformer, CT (On GTEM)</li>
</ul>
</li>
 	<li><strong>I2</strong> (P/N)
<ul>
 	<li>Unused 9 (On GTEM)</li>
</ul>
</li>
 	<li><strong>VN</strong>
<ul>
 	<li>Unused 9 (On GTEM)</li>
</ul>
</li>
 	<li><strong>VP</strong>
<ul>
 	<li>AC Mains Low Voltage Sample</li>
 	<li>Max 600mV RMS via Potential Divider</li>
 	<li>Fed via isolated supply AC Mains transformer</li>
</ul>
</li>
 	<li><strong>Reset</strong>
<ul>
 	<li>M90E26 can be reset when 0x789A is written to software reset register, SoftReset 0x00</li>
</ul>
</li>
 	<li><strong>User Select</strong>
<ul>
 	<li>High = UART Interface</li>
 	<li>Low = SPI Interface</li>
</ul>
</li>
 	<li><strong>Metering Mode</strong>
<ul>
 	<li>MMD0 and MMD1 are used to select the metering mode</li>
 	<li>GTEM solder pad links are provided on the PCB bottom.</li>
</ul>
</li>
</ul>
</li>
</ul>
<img class="wp-image-3023 alignleft" src="https://ditronix.net/wp-content/uploads/2023/01/ATM90E26-Metering-Mode-Options.jpg" alt="" width="315" height="244" />

&nbsp;
<ul>
 	<li><strong>Registers</strong>
<ul>
 	<li>CalStart register 0x20, is 0x6886 after power reset.  It should be set to 0x5678 when calibration is required.</li>
 	<li>CalStart register 0x20, should be set to 0x8765, after calibration.</li>
</ul>
</li>
</ul>

<BR>

**Other External Information That Maybe Of Interest** 

CT Clamp Report	
<li><strong><a href="https://docs.openenergymonitor.org/_downloads/79920cf9f5ee68a06810965bf002a92f/YhdcCTReportIss6.pdf" target="_blank" rel="noopener">CT Clamp</a></strong>
