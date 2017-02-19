# **Welcome to the XPS9360-macOS wiki!**

Credit goes out to Bozman88 for instructions gathered from https://www.tonymacx86.com/threads/guide-dell-xps-13-9360-on-macos-sierra-10-12-x-lts-long-term-support-guide.213141/
and to fv316 for his guide as well. - https://www.tonymacx86.com/threads/guide-dell-xps13-9360-2016-sierra-10-12-2.212335/
And of course @syscl, @Rehabman, @Pike, and many more that I will add here for all of their hard work and dedication and help creating all the fine tools, files, scripts and patches.

## XPS 13 9360 Specs & ID Info:
* Full ioreg output-




<HTML>
<HEAD>
<META NAME="GENERATOR" CONTENT="HWiNFO64 v5.44-3070">
<STYLE>
A { text-decoration: none }
A:hover { text-decoration: underline }
TD    { font:       80% verdana, tahoma, ms sans serif, arial; color: #000000; vertical-align: text-center; text-align: left }
TD.dn { font:       70% verdana, tahoma, ms sans serif, arial; color: #000000; vertical-align: text-center }
TD.di { font: bold  80% verdana, tahoma, ms sans serif, arial; color: #000000; vertical-align: text-center }
TD.ds { font: bold  80% verdana, tahoma, ms sans serif, arial; color: #000080; vertical-align: text-center }
TD.dt { font: bold 110% verdana, tahoma, ms sans serif, arial; color: #000080; vertical-align: text-center }
TD.pt { font: bold 140% verdana, tahoma, ms sans serif, arial; color: #000080; vertical-align: text-center }
</STYLE>
<TITLE>HWiNFO64 Report</TITLE>
</HEAD>
<BODY BGCOLOR="#FFFFFF">
<TABLE WIDTH="100%"><TD CLASS=pt>HWiNFO64 v5.44-3070<TR><TD></TABLE>
<TABLE>
<TR><TD WIDTH=16>&nbsp;<TD WIDTH=16><TD><TD><TD>
<TR><TD><B>Creation Time</B><TD><TD>18.02.2017 23:04<TD><TD>
</TABLE><BR><BR>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Current Computer]</I>
<TR><TD><TD CLASS=di>Computer Brand Name:<TD CLASS=di>DELL XPS 13 9360
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Operating System]</I>
<TR><TD><TD>Operating System:<TD>Microsoft Windows 10 (x64) Build 14393 (RS1)
<TR><TD><TD>UEFI Boot:<TD>Present
<TR><TD>&nbsp;<TD><TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Central Processor(s)<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[CPU Unit Count]</I>
<TR><TD><TD CLASS=di>Number Of Processor Packages (Physical):<TD CLASS=di>1
<TR><TD><TD CLASS=di>Number Of Processor Cores:<TD CLASS=di>2
<TR><TD><TD CLASS=di>Number Of Logical Processors:<TD CLASS=di>4
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Core i7-7500U<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Processor Name:<TD CLASS=di>Intel Core i7-7500U
<TR><TD><TD CLASS=di>Original Processor Frequency:<TD CLASS=di>2900.0 MHz
<TR><TD><TD CLASS=di>Original Processor Frequency [MHz]:<TD CLASS=di>2900
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>CPU ID:<TD>000806E9
<TR><TD><TD>CPU Brand Name:<TD>Intel(R) Core(TM) i7-7500U CPU @ 2.70GHz
<TR><TD><TD CLASS=dn>CPU Vendor:<TD CLASS=dn>GenuineIntel
<TR><TD><TD>CPU Stepping:<TD>H0
<TR><TD><TD>CPU Code Name:<TD>Kaby Lake-U
<TR><TD><TD>CPU S-Spec:<TD>SR2ZV, SR341
<TR><TD><TD>CPU Thermal Design Power (TDP):<TD>15.0 W
<TR><TD><TD>CPU Power Limits (Max):<TD>Power = Unlimited, Time = Unlimited
<TR><TD><TD>CPU Power Limit 1 - Long Duration:<TD> (15.00 W) (28.00 sec) [Unlocked]
<TR><TD><TD>CPU Power Limit 2 - Short Duration:<TD> (25.00 W) (2.44 ms) [Unlocked]
<TR><TD><TD>Configurable TDP Level 1 (Down):<TD>7.50 W (Unlimited range), 800 MHz
<TR><TD><TD>Configurable TDP Level 2 (Up):<TD>25.00 W (Unlimited range), 2900 MHz
<TR><TD><TD>Current Configurable TDP Level:<TD>Nominal [Unlocked]
<TR><TD><TD>CPU Type:<TD>Production Unit
<TR><TD><TD>CPU Platform:<TD>BGA1356/BGA1515
<TR><TD><TD>Microcode Update Revision:<TD>48
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>Number of CPU Cores:<TD>2
<TR><TD><TD>Number of Logical CPUs:<TD>4
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Operating Points]</I>
<TR><TD><TD>CPU MFM (LowPower):<TD>400.0 MHz = 4 x 100.0 MHz
<TR><TD><TD>CPU LFM (Minimum):<TD>400.0 MHz = 4 x 100.0 MHz
<TR><TD><TD>CPU HFM (Maximum):<TD>2900.0 MHz = 29 x 100.0 MHz
<TR><TD><TD>CPU Turbo:<TD>3500.0 MHz = 35 x 100.0 MHz [Unlocked]
<TR><TD><TD>CPU Current:<TD>3491.5 MHz = 35 x 99.8 MHz @ 1.0154 V
<TR><TD><TD>Ring Maximum:<TD>3300.0 MHz = 33.00 x 100.0 MHz
<TR><TD><TD>Ring Current:<TD>3291.9 MHz = 33.00 x 99.8 MHz
<TR><TD><TD>System Agent Current:<TD>798.0 MHz = 8.00 x 99.8 MHz
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>CPU Bus Type:<TD>Intel Direct Media Interface (DMI) v2.0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[IA Overclocking]</I>
<TR><TD><TD>Voltage Offset:<TD>Supported
<TR><TD><TD>Voltage Override:<TD>Supported
<TR><TD><TD>Ratio Overclocking:<TD>Not Supported
<TR><TD><TD>Fused Ratio Limit:<TD>35x
<TR><TD><TD>Voltage Mode:<TD>Interpolative
<TR><TD><TD>Voltage Offset:<TD>0 mV
<TR><TD><TD>IccMax:<TD>33.00 A
<TR><TD CLASS=ds COLSPAN=3><I>[GT Overclocking (Slice-EUs)]</I>
<TR><TD><TD>Voltage Offset:<TD>Supported
<TR><TD><TD>Voltage Override:<TD>Supported
<TR><TD><TD>Ratio Overclocking:<TD>Not Supported
<TR><TD><TD>Fused Ratio Limit:<TD>21x
<TR><TD><TD>Voltage Mode:<TD>Interpolative
<TR><TD><TD>Voltage Offset:<TD>0 mV
<TR><TD><TD>IccMax:<TD>35.00 A
<TR><TD CLASS=ds COLSPAN=3><I>[CLR (CBo/LLC/Ring Overclocking]</I>
<TR><TD><TD>Voltage Offset:<TD>Supported
<TR><TD><TD>Voltage Override:<TD>Supported
<TR><TD><TD>Ratio Overclocking:<TD>Not Supported
<TR><TD><TD>Fused Ratio Limit:<TD>33x
<TR><TD><TD>Voltage Mode:<TD>Interpolative
<TR><TD><TD>Voltage Offset:<TD>0 mV
<TR><TD><TD>IccMax:<TD>33.00 A
<TR><TD CLASS=ds COLSPAN=3><I>[GT Overclocking (Unslice-Fixed Functions)]</I>
<TR><TD><TD>Voltage Offset:<TD>Supported
<TR><TD><TD>Voltage Override:<TD>Supported
<TR><TD><TD>Ratio Overclocking:<TD>Not Supported
<TR><TD><TD>Fused Ratio Limit:<TD>21x
<TR><TD><TD>Voltage Mode:<TD>Interpolative
<TR><TD><TD>Voltage Offset:<TD>0 mV
<TR><TD><TD>IccMax:<TD>35.00 A
<TR><TD CLASS=ds COLSPAN=3><I>[Uncore/SA Overclocking]</I>
<TR><TD><TD>Voltage Offset:<TD>Supported
<TR><TD><TD>Voltage Override:<TD>Not Supported
<TR><TD><TD>Ratio Overclocking:<TD>Not Supported
<TR><TD><TD>Fused Ratio Limit:<TD>N/A
<TR><TD><TD>Voltage Mode:<TD>Interpolative
<TR><TD><TD>Voltage Offset:<TD>0 mV
<TR><TD><TD>IccMax:<TD>6.00 A
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Cache and TLB]</I>
<TR><TD><TD>L1 Cache:<TD>Instruction: 2 x 32 KBytes, Data: 2 x 32 KBytes
<TR><TD><TD>L2 Cache:<TD>Integrated: 2 x 256 KBytes
<TR><TD><TD>L3 Cache:<TD>4 MBytes
<TR><TD><TD CLASS=dn>Instruction TLB:<TD CLASS=dn>2MB/4MB Pages, Fully associative, 8 entries
<TR><TD><TD CLASS=dn>Data TLB:<TD CLASS=dn>4 KB Pages, 4-way set associative, 64 entries
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Enhanced Features]</I>
<TR><TD><TD CLASS=dn>Thermal Monitor 1:<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>Thermal Monitor 2:<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>Enhanced Intel SpeedStep (GV3):<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>Bi-directional PROCHOT#:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Extended Auto-HALT State C1E:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>MLC Streamer Prefetcher<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>MLC Spatial Prefetcher<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>DCU Streamer Prefetcher<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>DCU IP Prefetcher<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>Intel Dynamic Acceleration (IDA) Technology:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>Intel Dynamic FSB Switching:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>Intel Turbo Boost Technology:<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>Programmable Ratio Limits:<TD CLASS=dn>Supported, Disabled
<TR><TD><TD CLASS=dn>Programmable TDC/TDP Limits:<TD CLASS=dn>Supported, Disabled
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[CPU SKU Features]</I>
<TR><TD><TD CLASS=dn>Display HD Audio:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>DMI x4:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>DRAM ECC:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>DMI in Gen2 Mode:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>PEG in Gen2 Mode:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>1N Mode DDR Timings:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>2 DIMMs per Channel:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>X2APIC:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>Dual Memory Channel:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>Integrated GPU:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>DDR Overclocking:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>DDR3L:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>Maximum Memory Size per Channel:<TD CLASS=dn>32 GB (unlimited)
<TR><TD><TD CLASS=dn>Overclocking:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Additive Graphics:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>Additive Graphics:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>PCIe Gen 3:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>DMI Gen 3:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>DDR4:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>LPDDR3:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>BCLK OC Limit:<TD CLASS=dn>100 MHz
<TR><TD><TD CLASS=dn>Maximum Supported LPDDR3 Frequency:<TD CLASS=dn>1067 MHz
<TR><TD><TD CLASS=dn>Maximum Supported DDR4 Frequency:<TD CLASS=dn>1067 MHz
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Memory Ranges]</I>
<TR><TD><TD CLASS=dn>Maximum Physical Address Size:<TD CLASS=dn>39-bit (512 GBytes)
<TR><TD><TD CLASS=dn>Maximum Virtual Address Size:<TD CLASS=dn>48-bit (256 TBytes)
<TR><TD CLASS=ds COLSPAN=3><I>[MTRRs]</I>
<TR><TD><TD CLASS=dn>Range 80000000-100000000 (2048MB-4096MB) Type:<TD CLASS=dn>Uncacheable (UC)
<TR><TD><TD CLASS=dn>Range 7C000000-80000000 (1984MB-2048MB) Type:<TD CLASS=dn>Uncacheable (UC)
<TR><TD><TD CLASS=dn>Range 7B000000-7C000000 (1968MB-1984MB) Type:<TD CLASS=dn>Uncacheable (UC)
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Computer]</I>
<TR><TD><TD CLASS=di>Computer Brand Name:<TD CLASS=di>DELL XPS 13 9360
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Motherboard]</I>
<TR><TD><TD CLASS=di>Motherboard Model:<TD CLASS=di>DELL 0839Y6
<TR><TD><TD CLASS=di>Motherboard Chipset:<TD CLASS=di>Intel Kaby Lake-U Premium PCH
<TR><TD><TD>Motherboard Slots:<TD>1xPCI, 6xPCI Express x1, 1xPCI Express x2, 1xPCI Express x4, 1xPCI Express x16
<TR><TD><TD>PCI Express Version Supported:<TD>v3.0
<TR><TD><TD>USB Version Supported:<TD>v3.0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[BIOS]</I>
<TR><TD><TD>BIOS Manufacturer:<TD>Dell Inc.
<TR><TD><TD>BIOS Date:<TD>01/18/2017
<TR><TD><TD>BIOS Version:<TD>1.3.2
<TR><TD><TD>UEFI BIOS:<TD>Capable
</TABLE><BR><BR>
<TR><TD><TD>Device Name:<TD>I2C HID Device
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>IRQ:<TD>51
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PS/2 Compatible Mouse<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>PS/2 Compatible Mouse
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>IRQ:<TD>12
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>IRQ:<TD>12
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Standard PS/2 Keyboard<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Standard PS/2 Keyboard
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>0060
<TR><TD><TD>I/O Port:<TD>0000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>0060
<TR><TD><TD>I/O Port:<TD>0064
<TR><TD><TD>IRQ:<TD>1
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Legacy device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Legacy device
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>Memory Location:<TD>FF000000 - FFFFFFFF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>Memory Location:<TD>FF000000 - FFFFFFFF
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel(R) Serial IO GPIO Host Controller - INT344B<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Intel(R) Serial IO GPIO Host Controller - INT344B
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>Memory Location:<TD>FDAF0000 - FDAFFFFF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>Memory Location:<TD>FDAF0000 - FDAFFFFF
<TR><TD><TD>Memory Location:<TD>FDAE0000 - FDAEFFFF
<TR><TD><TD>Memory Location:<TD>FDAC0000 - FDACFFFF
<TR><TD><TD>IRQ:<TD>14
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard resources<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Motherboard resources
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>1854 - 1857
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>1854 - 1857
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Programmable interrupt controller<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Programmable interrupt controller
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>0020 - 0021
<TR><TD><TD>I/O Port:<TD>0030 - 0031
<TR><TD><TD>I/O Port:<TD>00A0 - 00A1
<TR><TD><TD>I/O Port:<TD>00B0 - 00B1
<TR><TD><TD>IRQ:<TD>1114369
<TR><TD><TD>IRQ:<TD>1114369
<TR><TD><TD>IRQ:<TD>1114369
<TR><TD><TD>IRQ:<TD>1114369
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>0020 - 0021
<TR><TD><TD>I/O Port:<TD>0024 - 0025
<TR><TD><TD>I/O Port:<TD>0028 - 0029
<TR><TD><TD>I/O Port:<TD>002C - 002D
<TR><TD><TD>I/O Port:<TD>0030 - 0031
<TR><TD><TD>I/O Port:<TD>0034 - 0035
<TR><TD><TD>I/O Port:<TD>0038 - 0039
<TR><TD><TD>I/O Port:<TD>003C - 003D
<TR><TD><TD>I/O Port:<TD>00A0 - 00A1
<TR><TD><TD>I/O Port:<TD>00A4 - 00A5
<TR><TD><TD>I/O Port:<TD>00A8 - 00A9
<TR><TD><TD>I/O Port:<TD>00AC - 00AD
<TR><TD><TD>I/O Port:<TD>00B0 - 00B1
<TR><TD><TD>I/O Port:<TD>00B4 - 00B5
<TR><TD><TD>I/O Port:<TD>00B8 - 00B9
<TR><TD><TD>I/O Port:<TD>00BC - 00BD
<TR><TD><TD>I/O Port:<TD>04D0 - 04D1
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System timer<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>System timer
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>0040 - 0043
<TR><TD><TD>DMA:<TD>0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>0040 - 0043
<TR><TD><TD>I/O Port:<TD>0050 - 0053
<TR><TD><TD>IRQ:<TD>0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>High precision event timer<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>High precision event timer
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>Memory Location:<TD>FED00000 - FED003FF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>Memory Location:<TD>FED00000 - FED003FF
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PCI Express Root Complex<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>PCI Express Root Complex
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>0000 - FFFFFFFF
<TR><TD><TD>Memory Location:<TD>000A0000 - 000BFFFF
<TR><TD><TD>Memory Location:<TD>000C4000 - 000C3FFF
<TR><TD><TD>Memory Location:<TD>000CC000 - 000CFFFF
<TR><TD><TD>Memory Location:<TD>000D4000 - 000D3FFF
<TR><TD><TD>Memory Location:<TD>000DC000 - 000DFFFF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>0000 - 0CF7
<TR><TD><TD>I/O Port:<TD>0D00 - FFFF
<TR><TD><TD>Memory Location:<TD>000A0000 - 000BFFFF
<TR><TD><TD>Memory Location:<TD>000C0000 - 000C3FFF
<TR><TD><TD>Memory Location:<TD>000C4000 - 000C7FFF
<TR><TD><TD>Memory Location:<TD>000C8000 - 000CBFFF
<TR><TD><TD>Memory Location:<TD>000CC000 - 000CFFFF
<TR><TD><TD>Memory Location:<TD>000D0000 - 000D3FFF
<TR><TD><TD>Memory Location:<TD>000D4000 - 000D7FFF
<TR><TD><TD>Memory Location:<TD>000D8000 - 000DBFFF
<TR><TD><TD>Memory Location:<TD>000DC000 - 000DFFFF
<TR><TD><TD>Memory Location:<TD>7F800000 - DFFFFFFF
<TR><TD><TD>Memory Location:<TD>FD000000 - FE7FFFFF
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System CMOS/real time clock<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>System CMOS/real time clock
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>0070 - 0077
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>0070 - 0077
<TR><TD><TD>IRQ:<TD>8
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard resources<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Motherboard resources
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>Memory Location:<TD>FED10000 - FED17FFF
<TR><TD><TD>Memory Location:<TD>FED20000 - FED3FFFF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>Memory Location:<TD>FED10000 - FED17FFF
<TR><TD><TD>Memory Location:<TD>FED18000 - FED18FFF
<TR><TD><TD>Memory Location:<TD>FED19000 - FED19FFF
<TR><TD><TD>Memory Location:<TD>E0000000 - EFFFFFFF
<TR><TD><TD>Memory Location:<TD>FED20000 - FED3FFFF
<TR><TD><TD>Memory Location:<TD>FED90000 - FED93FFF
<TR><TD><TD>Memory Location:<TD>FED45000 - FED8FFFF
<TR><TD><TD>Memory Location:<TD>FF000000 - FFFFFFFF
<TR><TD><TD>Memory Location:<TD>FEE00000 - FEEFFFFF
<TR><TD><TD>Memory Location:<TD>DFFE0000 - DFFFFFFF
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard resources<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Motherboard resources
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>002E - 002F
<TR><TD><TD>I/O Port:<TD>0065
<TR><TD><TD>I/O Port:<TD>0000 - 006F
<TR><TD><TD>I/O Port:<TD>0092
<TR><TD><TD>I/O Port:<TD>FFFF
<TR><TD><TD>IRQ:<TD>1114369
<TR><TD><TD>IRQ:<TD>1114369
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>002E - 002F
<TR><TD><TD>I/O Port:<TD>004E - 004F
<TR><TD><TD>I/O Port:<TD>0061
<TR><TD><TD>I/O Port:<TD>0063
<TR><TD><TD>I/O Port:<TD>0065
<TR><TD><TD>I/O Port:<TD>0067
<TR><TD><TD>I/O Port:<TD>0070
<TR><TD><TD>I/O Port:<TD>0080
<TR><TD><TD>I/O Port:<TD>0092
<TR><TD><TD>I/O Port:<TD>00B2 - 00B3
<TR><TD><TD>I/O Port:<TD>0680 - 069F
<TR><TD><TD>I/O Port:<TD>FFFF
<TR><TD><TD>I/O Port:<TD>FFFF
<TR><TD><TD>I/O Port:<TD>FFFF
<TR><TD><TD>I/O Port:<TD>1800 - 18FE
<TR><TD><TD>I/O Port:<TD>164E - 164F
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard resources<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Motherboard resources
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>Memory Location:<TD>FE029000 - FE029FFF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>Memory Location:<TD>FE029000 - FE029FFF
<TR><TD><TD>Memory Location:<TD>FE028000 - FE028FFF
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard resources<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Motherboard resources
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>FF00 - FFFE
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>FF00 - FFFE
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard resources<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Motherboard resources
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>Memory Location:<TD>FD000000 - FDABFFFF
<TR><TD><TD>Memory Location:<TD>FE036000 - FE03BFFF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>Memory Location:<TD>FD000000 - FDABFFFF
<TR><TD><TD>Memory Location:<TD>FDAD0000 - FDADFFFF
<TR><TD><TD>Memory Location:<TD>FDB00000 - FDFFFFFF
<TR><TD><TD>Memory Location:<TD>FE000000 - FE01FFFF
<TR><TD><TD>Memory Location:<TD>FE036000 - FE03BFFF
<TR><TD><TD>Memory Location:<TD>FE03D000 - FE3FFFFF
<TR><TD><TD>Memory Location:<TD>FE410000 - FE7FFFFF
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Microsoft ACPI-Compliant Embedded Controller<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Microsoft ACPI-Compliant Embedded Controller
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>0930
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>0930
<TR><TD><TD>I/O Port:<TD>0934
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>BIOS<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>BIOS Vendor:<TD>Dell Inc.
<TR><TD><TD>BIOS Version:<TD>1.3.2
<TR><TD><TD>BIOS Release Date:<TD>01/18/2017
<TR><TD><TD>BIOS Start Segment:<TD>F000
<TR><TD><TD>BIOS Size:<TD>16384 KBytes
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>System BIOS Version:<TD>1.3
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>ISA Support:<TD>Not Present
<TR><TD><TD>MCA Support:<TD>Not Present
<TR><TD><TD>EISA Support:<TD>Not Present
<TR><TD><TD>PCI Support:<TD>Present
<TR><TD><TD>PC Card (PCMCIA) Support:<TD>Not Present
<TR><TD><TD>Plug-and-Play Support:<TD>Present
<TR><TD><TD>APM Support:<TD>Not Present
<TR><TD><TD>Flash BIOS:<TD>Present
<TR><TD><TD>BIOS Shadow:<TD>Present
<TR><TD><TD>VL-VESA Support:<TD>Not Present
<TR><TD><TD>ESCD Support:<TD>Not Present
<TR><TD><TD>Boot from CD:<TD>Present
<TR><TD><TD>Selectable Boot:<TD>Present
<TR><TD><TD>BIOS ROM Socketed:<TD>Not Present
<TR><TD><TD>Boot from PC Card:<TD>Not Present
<TR><TD><TD>EDD Support:<TD>Present
<TR><TD><TD>NEC PC-98 Support:<TD>Not Present
<TR><TD><TD>ACPI Support:<TD>Present
<TR><TD><TD>USB Legacy Support:<TD>Present
<TR><TD><TD>AGP Support:<TD>Not Present
<TR><TD><TD>I2O Boot Support:<TD>Not Present
<TR><TD><TD>LS-120 Boot Support:<TD>Not Present
<TR><TD><TD>ATAPI ZIP Drive Boot Support:<TD>Not Present
<TR><TD><TD>IEE1394 Boot Support:<TD>Not Present
<TR><TD><TD>Smart Battery Support:<TD>Present
<TR><TD><TD>BIOS Boot Specification Support:<TD>Present
<TR><TD><TD>Function key-initiated Network Service Boot Support:<TD>Present
<TR><TD><TD>Targeted Content Distribution Support:<TD>Present
<TR><TD><TD>UEFI Specification Support:<TD>Present
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>System Manufacturer:<TD>Dell Inc.
<TR><TD><TD>Product Name:<TD>XPS 13 9360
<TR><TD><TD>Product Version:<TD>Unknown
<TR><TD><TD>Product Serial Number:<TD>*Removed*
<TR><TD><TD>UUID:<TD>{*Removed*}
<TR><TD><TD>SKU Number:<TD>075B
<TR><TD><TD>Family:<TD>XPS
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Mainboard<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Mainboard Manufacturer:<TD>Dell Inc.
<TR><TD><TD>Mainboard Name:<TD>0839Y6
<TR><TD><TD>Mainboard Version:<TD>A00
<TR><TD><TD>Mainboard Serial Number:<TD>*Removed*
<TR><TD><TD>Asset Tag:<TD>Unknown
<TR><TD><TD>Location in chassis:<TD>Unknown
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System Enclosure<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Manufacturer:<TD>Dell Inc.
<TR><TD><TD>Case Type:<TD>LapTop
<TR><TD><TD>Version:<TD>Unknown
<TR><TD><TD>Serial Number:<TD>*Removed*
<TR><TD><TD>Asset Tag Number:<TD>Unknown
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>On Board Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Description:<TD>&quot;Intel HD Graphics&quot;
<TR><TD><TD>Device Type:<TD>Video Adapter
<TR><TD><TD>Device Status:<TD>Enabled
<TR><TD>&nbsp;<TD><TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>OEM Strings<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD><TD>Dell System
<TR><TD><TD><TD>1[075B]
<TR><TD><TD><TD>3[1.0]
<TR><TD><TD><TD>12[www.dell.com]
<TR><TD><TD><TD>14[1]
<TR><TD><TD><TD>15[0]
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System Configuration Options<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD><TD>Default string
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System Event Log<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Built-in Pointing Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Type:<TD>Touch Pad
<TR><TD><TD>Interface Type:<TD>Bus mouse
<TR><TD><TD>Number of Buttons:<TD>2
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System Power Controls<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System Boot Information<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Boot Status:<TD>No error occured
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Management Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Description:<TD>LM78-1
<TR><TD><TD>Device Type:<TD>National Semiconductor LM78
<TR><TD><TD>Device Address:<TD>I/O: 0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Management Device Threshold Data<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Management Device Threshold Data<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Management Device Threshold Data<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>On Board Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Description:<TD> Onboard IGD
<TR><TD><TD>Device Type:<TD>Video Adapter
<TR><TD><TD>Device Status:<TD>Enabled
<TR><TD>&nbsp;<TD><TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>On Board Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Description:<TD> Onboard LAN
<TR><TD><TD>Device Type:<TD>Ethernet Adapter
<TR><TD><TD>Device Status:<TD>Enabled
<TR><TD>&nbsp;<TD><TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>On Board Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Description:<TD> Onboard 1394
<TR><TD><TD>Device Type:<TD>Unknown
<TR><TD><TD>Device Status:<TD>Enabled
<TR><TD>&nbsp;<TD><TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connectors<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>USB<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>USB
<TR><TD><TD>Internal Reference:<TD>JUSB1
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>USB1
<TR><TD><TD>External Connector Type:<TD>Access Bus (USB)
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>USB<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>USB
<TR><TD><TD>Internal Reference:<TD>JUSB2
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>USB2
<TR><TD><TD>External Connector Type:<TD>Access Bus (USB)
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>None<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>None
<TR><TD><TD>Internal Reference:<TD>JSD1
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Cardreader
<TR><TD><TD>External Connector Type:<TD>Unknown
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Audio Port<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Audio Port
<TR><TD><TD>Internal Reference:<TD>JHP1
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Audio Jack
<TR><TD><TD>External Connector Type:<TD>Mini-jack (headphones)
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>USB<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>USB
<TR><TD><TD>Internal Reference:<TD>JTypeC
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>USB3
<TR><TD><TD>External Connector Type:<TD>Access Bus (USB)
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JeDP1 - eDP
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JNGFF1 - WLAN/BT/Wigig CONN
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JNGFF2 - HDD
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Keyboard Port<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Keyboard Port
<TR><TD><TD>Internal Reference:<TD>JKBTP1 - Keyboard
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JFAN1 - CPU FAN
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Audio Port<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Audio Port
<TR><TD><TD>Internal Reference:<TD>JSPK1 - Speaker
<TR><TD><TD>Internal Connector Type:<TD>Mini-jack (headphones)
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JXDP1 - CPU XDP Port
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JAPS1 - Automatic Power
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JLPDE1 - 80 PORT
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JDEG1 - Debug PORT
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JRTC1 - RTC
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System Slots<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J6B2<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J6B2
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>16x / x16
<TR><TD><TD>Slot Length:<TD>Long
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J6B1<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J6B1
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>1x / x1
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J6D1<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J6D1
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>1x / x1
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J7B1<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J7B1
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>1x / x1
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J8B4<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J8B4
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>1x / x1
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J8D1<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J8D1
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>1x / x1
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J8D2<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J8D2
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>1x / x1
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J8B3<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J8B3
<TR><TD><TD>Slot Type:<TD>PCI
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>32-bit
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel ME<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[ME Host Status]</I>
<TR><TD><TD>ME Current Working State:<TD>Normal
<TR><TD><TD>Manufacturing Mode:<TD>Not Active
<TR><TD><TD>ME Current Operation Mode:<TD>Normal
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Intel Manageability Engine Features]</I>
<TR><TD><TD>Intel ME Version:<TD>11.6, Build 1142, Hot Fix 1
<TR><TD><TD>Intel ME Recovery Image Version:<TD>11.6, Build 1142, Hot Fix 1
<TR><TD><TD>Intel ME FITC Version:<TD>11.5, Build 1006, Hot Fix 1
<TR><TD><TD>Intel AMT Version:<TD>11.6.1, Build 1142
<TR><TD><TD>Intel AMT Applications Version:<TD>11.6.1
<TR><TD><TD>Flash Version:<TD>11.6.1
<TR><TD><TD>Netstack Version:<TD>11.6.1
<TR><TD><TD>Recovery Version:<TD>11.6.1, Build 1142
<TR><TD><TD>BIOS Version:<TD>1.0.7
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[ME Firmware Capabilities]</I>
<TR><TD><TD>Full Network Manageability:<TD>Not Capable
<TR><TD><TD>Standard Network Manageability:<TD>Not Capable
<TR><TD><TD>Manageability (AMT):<TD>Not Capable
<TR><TD><TD>Small Business Advantage:<TD>Not Capable
<TR><TD><TD>MEI3:<TD>Not Capable
<TR><TD><TD>Intel Anti-Theft:<TD>Not Capable
<TR><TD><TD>Capability Licensing Service:<TD>Capable
<TR><TD><TD>Virtualization Engine:<TD>Not Capable
<TR><TD><TD>Intel Sensor Hub (ISH):<TD>Not Capable
<TR><TD><TD>ICC Over Clocking:<TD>Not Capable
<TR><TD><TD>Protected Audio Video Path (PAVP):<TD>Capable
<TR><TD><TD>Network Frame Forwarder (NFF):<TD>Not Capable
<TR><TD><TD>Remote PC Assist (RPAT):<TD>Not Capable
<TR><TD><TD>IPV6:<TD>Not Capable
<TR><TD><TD>KVM Remote Control:<TD>Not Capable
<TR><TD><TD>Outbreak Containment Heuristic (OCH):<TD>Not Capable
<TR><TD><TD>Dynamic Application Loader (DAL):<TD>Capable
<TR><TD><TD>Cipher Transport Layer (TLS):<TD>Not Capable
<TR><TD><TD>Wireless LAN (WLAN):<TD>Not Capable
<TR><TD><TD>Platform Trust Technology (PTT):<TD>Capable
<TR><TD><TD>Near Field Communication (NFC):<TD>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[ME Firmware Feature State]</I>
<TR><TD><TD>Full Network Manageability:<TD>Disabled
<TR><TD><TD>Standard Network Manageability:<TD>Disabled
<TR><TD><TD>Manageability (AMT):<TD>Disabled
<TR><TD><TD>Small Business Advantage:<TD>Not Capable
<TR><TD><TD>MEI3:<TD>Not Capable
<TR><TD><TD>Intel Anti-Theft:<TD>Disabled
<TR><TD><TD>Capability Licensing Service:<TD>Enabled
<TR><TD><TD>Virtualization Engine:<TD>Disabled
<TR><TD><TD>Intel Sensor Hub (ISH):<TD>Disabled
<TR><TD><TD>ICC Over Clocking:<TD>Disabled
<TR><TD><TD>Protected Audio Video Path (PAVP):<TD>Enabled
<TR><TD><TD>Network Frame Forwarder (NFF):<TD>Not Capable
<TR><TD><TD>Remote PC Assist (RPAT):<TD>Disabled
<TR><TD><TD>IPV6:<TD>Disabled
<TR><TD><TD>KVM Remote Control:<TD>Disabled
<TR><TD><TD>Outbreak Containment Heuristic (OCH):<TD>Disabled
<TR><TD><TD>Dynamic Application Loader (DAL):<TD>Capable
<TR><TD><TD>Cipher Transport Layer (TLS):<TD>Disabled
<TR><TD><TD>Wireless LAN (WLAN):<TD>Disabled
<TR><TD><TD>Platform Trust Technology (PTT):<TD>Disabled
<TR><TD><TD>Near Field Communication (NFC):<TD>Disabled
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[ME Firmware Platform Type]</I>
<TR><TD><TD>Platform Target Usage Type:<TD>Mobile
<TR><TD><TD>Platform Target Market Type:<TD>Consumer
<TR><TD><TD>SKU:<TD>Regular SKU
<TR><TD><TD>ME Firmware Image Type:<TD>5.0MB Firmware
<TR><TD><TD>Platform Brand:<TD>None
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>Host ME Region Flash Protection Override (HMRFPO) Status:<TD>Locked
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Memory<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General information]</I>
<TR><TD><TD>Total Memory Size:<TD>16235 MBytes
<TR><TD><TD>Total Memory Size [MB]:<TD>16235
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Current Performance Settings]</I>
<TR><TD><TD>Maximum Supported Memory Clock:<TD>1066.7 MHz
<TR><TD><TD>Current Memory Clock:<TD>931.1 MHz
<TR><TD><TD>Current Timing (tCAS-tRCD-tRP-tRAS):<TD>14-17-17-40
<TR><TD><TD>Memory Runs At:<TD>Dual-Channel
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>Command Rate:<TD>1T
<TR><TD><TD>Read to Read Delay (tRD_RD) Same Rank:<TD>4T
<TR><TD><TD>Read to Read Delay (tRD_RD) Different Rank:<TD>4T
<TR><TD><TD>Read to Read Delay (tRD_RD) Different DIMM:<TD>8T
<TR><TD><TD>Write to Write Delay (tWR_WR) Same Rank:<TD>4T
<TR><TD><TD>Write to Write Delay (tWR_WR) Different Rank:<TD>4T
<TR><TD><TD>Write to Write Delay (tWR_WR) Different DIMM:<TD>7T
<TR><TD><TD>Read to Write Delay (tRD_WR) Same Rank:<TD>14T
<TR><TD><TD>Read to Write Delay (tRD_WR) Different Rank:<TD>14T
<TR><TD><TD>Read to Write Delay (tRD_WR) Different DIMM:<TD>15T
<TR><TD><TD>Write to Read Delay (tWR_RD) Same Rank (tWTR):<TD>25T
<TR><TD><TD>Write to Read Delay (tWR_RD) Different Rank:<TD>25T
<TR><TD><TD>Write to Read Delay (tWR_RD) Different DIMM:<TD>8T
<TR><TD><TD>RAS# to RAS# Delay (tRRD):<TD>10T
<TR><TD><TD>Refresh Cycle Time (tRFC):<TD>196T
<TR><TD><TD>Four Activate Window (tFAW):<TD>47T
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Bus<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PCI Bus #0<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Kaby Lake-U - Host Bridge/DRAM Controller [H0]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Kaby Lake-U - Host Bridge/DRAM Controller [H0]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Kaby Lake-U - Host Bridge/DRAM Controller [H0]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Host-to-PCI Bridge
<TR><TD><TD>Revision ID:<TD>2 [H0]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:0:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_5904&amp;SUBSYS_075B1028&amp;REV_02
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>N/A
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Intel(R) Xeon(R) E3 - 1200 v6/7th Gen Intel(R) Core(TM) Host Bridge/DRAM Registers - 5904
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_5904&amp;SUBSYS_075B1028&amp;REV_02\3&amp;11583659&amp;0&amp;00
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Kaby Lake-U GT2 - Integrated Graphics Controller [H0]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Kaby Lake-U GT2 - Integrated Graphics Controller [H0]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Kaby Lake-U GT2 - Integrated Graphics Controller [H0]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>VGA Compatible Adapter
<TR><TD><TD>Revision ID:<TD>2 [H0]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:2:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_5916&amp;SUBSYS_075B1028&amp;REV_02
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>1.1
<TR><TD><TD>Current Link Width:<TD>Not negotiated
<TR><TD><TD>Device/Port Type:<TD>Root Complex Integrated Endpoint
<TR><TD><TD>Slot Implemented:<TD>No
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>None
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>Disabled
<TR><TD><TD>L0s Exit Latency:<TD>&lt; 64 ns
<TR><TD><TD>L1 Exit Latency:<TD>&lt; 1 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>DB000000
<TR><TD><TD>Memory Base Address 2<TD>90000000
<TR><TD><TD>I/O Base Address 4<TD>F000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel Corporation
<TR><TD><TD>Driver Description:<TD>Intel(R) HD Graphics 620
<TR><TD><TD>Driver Provider:<TD>Intel Corporation
<TR><TD><TD>Driver Version:<TD>21.20.16.4526
<TR><TD><TD>Driver Date:<TD>22-Sep-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_5916&amp;SUBSYS_075B1028&amp;REV_02\3&amp;11583659&amp;0&amp;10
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake - Dynamic Platform &amp; Thermal Framework Processor Participant<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake - Dynamic Platform &amp; Thermal Framework Processor Participant
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake - Dynamic Platform &amp; Thermal Framework Processor Participant
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Data Acquisition/Signal Processing Controller
<TR><TD><TD>Revision ID:<TD>2
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:4:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_1903&amp;SUBSYS_075B1028&amp;REV_02
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>IRQ16
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>FE020000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel
<TR><TD><TD>Driver Description:<TD>Intel(R) Dynamic Platform and Thermal Framework Processor Participant
<TR><TD><TD>Driver Provider:<TD>Intel
<TR><TD><TD>Driver Version:<TD>8.2.11000.2996
<TR><TD><TD>Driver Date:<TD>09-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_1903&amp;SUBSYS_075B1028&amp;REV_02\3&amp;11583659&amp;0&amp;20
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - USB 3.0 xHCI Controller  [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - USB 3.0 xHCI Controller  [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - USB 3.0 xHCI Controller  [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>USB xHCI Controller
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:20:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D2F&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>DC710000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>USB Version Supported:<TD>3.0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Generic USB xHCI Host Controller
<TR><TD><TD>Driver Description:<TD>USB xHCI Compliant Host Controller
<TR><TD><TD>Driver Provider:<TD>Microsoft
<TR><TD><TD>Driver Version:<TD>10.0.14393.0
<TR><TD><TD>Driver Date:<TD>14-Jul-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D2F&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;A0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>USB Root Hub<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port1] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port2] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port3] : Dell Wireless 1830 Bluetooth 4.1 LE<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Device Information]</I>
<TR><TD><TD>Device Manufacturer:<TD>-
<TR><TD><TD>Product Name:<TD>-
<TR><TD><TD>Serial Number:<TD>-
<TR><TD><TD>USB Version Supported:<TD>2.00
<TR><TD><TD>USB Device Speed:<TD>USB 1.1 Full-speed
<TR><TD><TD>Driver Description:<TD>Dell Wireless 1830 Bluetooth 4.1 LE
<TR><TD><TD>Hardware ID:<TD>USB\VID_0A5C&amp;PID_6410
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Broadcom
<TR><TD><TD>Driver Description:<TD>Dell Wireless 1830 Bluetooth 4.1 LE
<TR><TD><TD>Driver Provider:<TD>Broadcom Corporation
<TR><TD><TD>Driver Version:<TD>12.0.1.750
<TR><TD><TD>Driver Date:<TD>22-Sep-2015
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>USB\VID_0A5C&amp;PID_6410\441CA8E26EA0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port4] : USB Input Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Device Information]</I>
<TR><TD><TD>Device Manufacturer:<TD>-
<TR><TD><TD>Product Name:<TD>-
<TR><TD><TD>Serial Number:<TD>-
<TR><TD><TD>USB Version Supported:<TD>2.00
<TR><TD><TD>USB Device Speed:<TD>USB 1.1 Full-speed
<TR><TD><TD>Driver Description:<TD>USB Input Device
<TR><TD><TD>Hardware ID:<TD>USB\VID_04F3&amp;PID_20D0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>(Standard system devices)
<TR><TD><TD>Driver Description:<TD>USB Input Device
<TR><TD><TD>Driver Provider:<TD>Microsoft
<TR><TD><TD>Driver Version:<TD>10.0.14393.0
<TR><TD><TD>Driver Date:<TD>20-Jun-2006
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>USB\VID_04F3&amp;PID_20D0\5&amp;301CB6BA&amp;0&amp;4
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port5] : USB Composite Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Device Information]</I>
<TR><TD><TD>Device Manufacturer:<TD>-
<TR><TD><TD>Product Name:<TD>-
<TR><TD><TD>Serial Number:<TD>-
<TR><TD><TD>USB Version Supported:<TD>2.01
<TR><TD><TD>USB Device Speed:<TD>USB 2.0 High-speed
<TR><TD><TD>Driver Description:<TD>USB Composite Device
<TR><TD><TD>Hardware ID:<TD>USB\VID_0BDA&amp;PID_568B
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>(Standard USB Host Controller)
<TR><TD><TD>Driver Description:<TD>USB Composite Device
<TR><TD><TD>Driver Provider:<TD>Microsoft
<TR><TD><TD>Driver Version:<TD>10.0.14393.0
<TR><TD><TD>Driver Date:<TD>20-Jun-2006
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>USB\VID_0BDA&amp;PID_568B\200901010001
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port6] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port7] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port8] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port9] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port10] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port11] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port12] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port13] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port14] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port15] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port16] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port17] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port18] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake/Kaby Lake-U/Y PCH - Thermal Subsystem [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake/Kaby Lake-U/Y PCH - Thermal Subsystem [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake/Kaby Lake-U/Y PCH - Thermal Subsystem [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Data Acquisition/Signal Processing Controller
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:20:2
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D31&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTC#
<TR><TD><TD>Memory Base Address 0<TD>DC734000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O Thermal subsystem - 9D31
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>31-Dec-1969
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D31&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;A2
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - LPSS: I2C Controller #0 [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - LPSS: I2C Controller #0 [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - LPSS: I2C Controller #0 [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Data Acquisition/Signal Processing Controller
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:21:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D60&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>IRQ16
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>FE03C000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel Corporation
<TR><TD><TD>Driver Description:<TD>Intel(R) Serial IO I2C Host Controller - 9D60
<TR><TD><TD>Driver Provider:<TD>Intel Corporation
<TR><TD><TD>Driver Version:<TD>30.100.1633.3
<TR><TD><TD>Driver Date:<TD>08-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D60&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;A8
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - LPSS: I2C Controller #1 [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - LPSS: I2C Controller #1 [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - LPSS: I2C Controller #1 [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Data Acquisition/Signal Processing Controller
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:21:1
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D61&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>IRQ17
<TR><TD><TD>Interrupt Pin:<TD>INTB#
<TR><TD><TD>Memory Base Address 0<TD>FE035000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel Corporation
<TR><TD><TD>Driver Description:<TD>Intel(R) Serial IO I2C Host Controller - 9D61
<TR><TD><TD>Driver Provider:<TD>Intel Corporation
<TR><TD><TD>Driver Version:<TD>30.100.1633.3
<TR><TD><TD>Driver Date:<TD>08-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D61&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;A9
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - CSME: HECI #1 [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - CSME: HECI #1 [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - CSME: HECI #1 [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Communication Device
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:22:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D3A&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>FE034000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel
<TR><TD><TD>Driver Description:<TD>Intel(R) Management Engine Interface 
<TR><TD><TD>Driver Provider:<TD>Intel
<TR><TD><TD>Driver Version:<TD>11.6.0.1026
<TR><TD><TD>Driver Date:<TD>31-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D3A&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;B0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - PCI Express Root Port #1 [A1/C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #1 [A1/C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #1 [A1/C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>PCI-to-PCI Bridge
<TR><TD><TD>Revision ID:<TD>F1 [A1/C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:28:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D10&amp;SUBSYS_00000000&amp;REV_F1
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>3.0
<TR><TD><TD>Maximum Link Width:<TD>2x
<TR><TD><TD>Current Link Width:<TD>Not negotiated
<TR><TD><TD>Maximum Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Current Link Speed:<TD>2.5 GT/s
<TR><TD><TD>Device/Port Type:<TD>Root Port of PCI Express Root Complex
<TR><TD><TD>Slot Implemented:<TD>Yes
<TR><TD><TD>Hot-Plug:<TD>Capable
<TR><TD><TD>Hot-Plug Surprise:<TD>Capable
<TR><TD><TD>Slot Power Limit:<TD>25.000 W
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>None
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>Disabled
<TR><TD><TD>L0s Exit Latency:<TD>&gt;4 us
<TR><TD><TD>L1 Exit Latency:<TD>8 - 16 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O PCI Express Root Port #1 - 9D10
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D10&amp;SUBSYS_075B1028&amp;REV_F1\3&amp;11583659&amp;0&amp;E0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PCI Express x2 Bus #1<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - PCI Express Root Port #5 [A1/C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #5 [A1/C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #5 [A1/C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>PCI-to-PCI Bridge
<TR><TD><TD>Revision ID:<TD>F1 [A1/C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:28:4
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D14&amp;SUBSYS_00000000&amp;REV_F1
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>3.0
<TR><TD><TD>Maximum Link Width:<TD>1x
<TR><TD><TD>Current Link Width:<TD>1x
<TR><TD><TD>Maximum Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Current Link Speed:<TD>2.5 GT/s
<TR><TD><TD>Device/Port Type:<TD>Root Port of PCI Express Root Complex
<TR><TD><TD>Slot Implemented:<TD>Yes
<TR><TD><TD>Hot-Plug:<TD>Not Capable
<TR><TD><TD>Hot-Plug Surprise:<TD>Not Capable
<TR><TD><TD>Slot Power Limit:<TD>10.000 W
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>L1
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>L1 Entry
<TR><TD><TD>L0s Exit Latency:<TD>512 ns - 1 us
<TR><TD><TD>L1 Exit Latency:<TD>8 - 16 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O PCI Express Root Port #5 - 9D14
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D14&amp;SUBSYS_075B1028&amp;REV_F1\3&amp;11583659&amp;0&amp;E4
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PCI Express x1 Bus #58<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Broadcom BCM15700A2 802.11ac Wireless Network Adapter<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Broadcom BCM15700A2 802.11ac Wireless Network Adapter
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Broadcom BCM15700A2 802.11ac Wireless Network Adapter
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Network Adapter
<TR><TD><TD>Revision ID:<TD>1
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>58:0:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_14E4&amp;DEV_43BA&amp;SUBSYS_00241028&amp;REV_01
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>1.1
<TR><TD><TD>Maximum Link Width:<TD>1x
<TR><TD><TD>Current Link Width:<TD>1x
<TR><TD><TD>Maximum Link Speed:<TD>2.5 GT/s
<TR><TD><TD>Current Link Speed:<TD>2.5 GT/s
<TR><TD><TD>Device/Port Type:<TD>PCI Express Endpoint
<TR><TD><TD>Slot Implemented:<TD>No
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>L0s and L1
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>L1 Entry
<TR><TD><TD>L0s Exit Latency:<TD>1 - 2 us
<TR><TD><TD>L1 Exit Latency:<TD>16 - 32 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>DC4F8000
<TR><TD><TD>Memory Base Address 2<TD>DC000000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Broadcom
<TR><TD><TD>Driver Description:<TD>Dell Wireless 1830 802.11ac
<TR><TD><TD>Driver Provider:<TD>Broadcom
<TR><TD><TD>Driver Version:<TD>1.566.0.0
<TR><TD><TD>Driver Date:<TD>03-Jan-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_14E4&amp;DEV_43BA&amp;SUBSYS_00241028&amp;REV_01\4&amp;28B30D5C&amp;0&amp;00E4
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - PCI Express Root Port #6 [A1/C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #6 [A1/C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #6 [A1/C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>PCI-to-PCI Bridge
<TR><TD><TD>Revision ID:<TD>F1 [A1/C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:28:5
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D15&amp;SUBSYS_00000000&amp;REV_F1
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>3.0
<TR><TD><TD>Maximum Link Width:<TD>1x
<TR><TD><TD>Current Link Width:<TD>1x
<TR><TD><TD>Maximum Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Current Link Speed:<TD>5.0 GT/s
<TR><TD><TD>Device/Port Type:<TD>Root Port of PCI Express Root Complex
<TR><TD><TD>Slot Implemented:<TD>Yes
<TR><TD><TD>Hot-Plug:<TD>Not Capable
<TR><TD><TD>Hot-Plug Surprise:<TD>Not Capable
<TR><TD><TD>Slot Power Limit:<TD>10.000 W
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>L1
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>L1 Entry
<TR><TD><TD>L0s Exit Latency:<TD>512 ns - 1 us
<TR><TD><TD>L1 Exit Latency:<TD>8 - 16 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTB#
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O PCI Express Root Port #6 - 9D15
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D15&amp;SUBSYS_075B1028&amp;REV_F1\3&amp;11583659&amp;0&amp;E5
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PCI Express x1 Bus #59<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>RealTek Semiconductor PCI-E Card Reader<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>RealTek Semiconductor PCI-E Card Reader
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>RealTek Semiconductor PCI-E Card Reader
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown
<TR><TD><TD>Revision ID:<TD>1
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>59:0:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_10EC&amp;DEV_525A&amp;SUBSYS_075B1028&amp;REV_01
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>2.0
<TR><TD><TD>Maximum Link Width:<TD>1x
<TR><TD><TD>Current Link Width:<TD>1x
<TR><TD><TD>Maximum Link Speed:<TD>5.0 GT/s
<TR><TD><TD>Current Link Speed:<TD>5.0 GT/s
<TR><TD><TD>Device/Port Type:<TD>PCI Express Endpoint
<TR><TD><TD>Slot Implemented:<TD>No
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>L0s and L1
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>L1 Entry
<TR><TD><TD>L0s Exit Latency:<TD>&gt;4 us
<TR><TD><TD>L1 Exit Latency:<TD>32 - 64 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 1<TD>DC6FF000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Realtek Semiconductor Corp.
<TR><TD><TD>Driver Description:<TD>Realtek PCIE CardReader
<TR><TD><TD>Driver Provider:<TD>Realtek Semiconductor Corp.
<TR><TD><TD>Driver Version:<TD>10.0.14393.21292
<TR><TD><TD>Driver Date:<TD>08-Nov-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_10EC&amp;DEV_525A&amp;SUBSYS_075B1028&amp;REV_01\4&amp;2878BC8&amp;0&amp;00E5
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - PCI Express Root Port #9 [A1/C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #9 [A1/C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #9 [A1/C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>PCI-to-PCI Bridge
<TR><TD><TD>Revision ID:<TD>F1 [A1/C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:29:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D18&amp;SUBSYS_00000000&amp;REV_F1
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>3.0
<TR><TD><TD>Maximum Link Width:<TD>4x
<TR><TD><TD>Current Link Width:<TD>4x
<TR><TD><TD>Maximum Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Current Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Device/Port Type:<TD>Root Port of PCI Express Root Complex
<TR><TD><TD>Slot Implemented:<TD>Yes
<TR><TD><TD>Hot-Plug:<TD>Not Capable
<TR><TD><TD>Hot-Plug Surprise:<TD>Not Capable
<TR><TD><TD>Slot Power Limit:<TD>25.000 W
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>L1
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>L1 Entry
<TR><TD><TD>L0s Exit Latency:<TD>512 ns - 1 us
<TR><TD><TD>L1 Exit Latency:<TD>8 - 16 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O PCI Express Root Port #9 - 9D18
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D18&amp;SUBSYS_075B1028&amp;REV_F1\3&amp;11583659&amp;0&amp;E8
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PCI Express x4 Bus #60<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Toshiba AIS, Device ID: 0115<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Toshiba AIS, Device ID: 0115
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Toshiba AIS, Device ID: 0115
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>NVMe Controller
<TR><TD><TD>Revision ID:<TD>1
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>60:0:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_1179&amp;DEV_0115&amp;SUBSYS_00011179&amp;REV_01
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>3.0
<TR><TD><TD>Maximum Link Width:<TD>4x
<TR><TD><TD>Current Link Width:<TD>4x
<TR><TD><TD>Maximum Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Current Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Device/Port Type:<TD>PCI Express Endpoint
<TR><TD><TD>Slot Implemented:<TD>No
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>L1
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>L1 Entry
<TR><TD><TD>L0s Exit Latency:<TD>&gt;4 us
<TR><TD><TD>L1 Exit Latency:<TD>2 - 4 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>DC500000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Standard NVM Express Controller
<TR><TD><TD>Driver Description:<TD>Standard NVM Express Controller
<TR><TD><TD>Driver Provider:<TD>Microsoft
<TR><TD><TD>Driver Version:<TD>10.0.14393.0
<TR><TD><TD>Driver Date:<TD>20-Jun-2006
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_1179&amp;DEV_0115&amp;SUBSYS_00011179&amp;REV_01\4&amp;31408D3D&amp;0&amp;00E8
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Kaby Lake-U Premium PCH - LPC/eSPI Controller [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Kaby Lake-U Premium PCH - LPC/eSPI Controller [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Kaby Lake-U Premium PCH - LPC/eSPI Controller [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>PCI-to-ISA Bridge
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:31:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D58&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>N/A
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 7th Generation Intel(R) Processor Family I/O LPC Controller (U Premium) - 9D58
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D58&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;F8
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake/Kaby Lake-U/Y/ PCH - Power Management Controller [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake/Kaby Lake-U/Y/ PCH - Power Management Controller [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake/Kaby Lake-U/Y/ PCH - Power Management Controller [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Memory
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:31:2
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D21&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>N/A
<TR><TD><TD>Memory Base Address 0<TD>DC72C000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O PMC - 9D21
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D21&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;FA
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Kaby Lake-U/Y PCH - High Definition Audio Controller<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Kaby Lake-U/Y PCH - High Definition Audio Controller
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Kaby Lake-U/Y PCH - High Definition Audio Controller
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Mixed mode device
<TR><TD><TD>Revision ID:<TD>21
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:31:3
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>32
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D71&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>FE030000
<TR><TD><TD>Memory Base Address 4<TD>FE400000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel(R) Corporation
<TR><TD><TD>Driver Description:<TD>Intel(R) Smart Sound Technology (Intel(R) SST) Audio Controller
<TR><TD><TD>Driver Provider:<TD>Intel(R) Corporation
<TR><TD><TD>Driver Version:<TD>9.21.0.1680
<TR><TD><TD>Driver Date:<TD>03-Nov-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D71&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;FB
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake/Kaby Lake-U/Y PCH - SMBus Host Controller [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake/Kaby Lake-U/Y PCH - SMBus Host Controller [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake/Kaby Lake-U/Y PCH - SMBus Host Controller [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>SMBus (System Management Bus)
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:31:4
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D23&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>DC730000
<TR><TD><TD>I/O Base Address 4<TD>F040
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O SMBUS - 9D23
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D23&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;FC
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Video Adapter<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel HD Graphics 620<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Video chipset]</I>
<TR><TD><TD CLASS=di>Video Chipset:<TD CLASS=di>Intel HD Graphics 620
<TR><TD><TD CLASS=di>Video Chipset Codename:<TD CLASS=di>Kaby Lake-U GT2
<TR><TD><TD>Video Memory:<TD>1024 MBytes
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Video Card]</I>
<TR><TD><TD CLASS=di>Video Card:<TD CLASS=di>Intel Kaby Lake-U GT2 - Integrated Graphics Controller [H0] [DELL]
<TR><TD><TD>Video Bus:<TD>Integrated
<TR><TD><TD CLASS=dn>Video RAMDAC:<TD CLASS=dn>Internal
<TR><TD><TD CLASS=dn>Video BIOS Version:<TD CLASS=dn>Unknown
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Performance]</I>
<TR><TD><TD>Video Unit Clock:<TD>400.0 MHz
<TR><TD><TD>Memory Clock:<TD>931.0 MHz
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_5916&amp;SUBSYS_075B1028&amp;REV_02
<TR><TD><TD CLASS=dn>PCI Location (Bus:Dev:Fnc):<TD CLASS=dn>0:02:0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel Corporation
<TR><TD><TD>Driver Description:<TD>Intel(R) HD Graphics 620
<TR><TD><TD>Driver Provider:<TD>Intel Corporation
<TR><TD><TD>Driver Version:<TD>21.20.16.4526
<TR><TD><TD>Driver Date:<TD>22-Sep-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_5916&amp;SUBSYS_075B1028&amp;REV_02\3&amp;11583659&amp;0&amp;10
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Monitor<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Sharp [Unknown Model: SHP144A]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General information]</I>
<TR><TD><TD CLASS=di>Monitor Name:<TD CLASS=di>Sharp [Unknown Model: SHP144A]
<TR><TD><TD CLASS=di>Monitor Name (Manuf):<TD CLASS=di>LQ133Z1 [DELL P/N: RXN49]
<TR><TD><TD>Serial Number:<TD>Unknown
<TR><TD><TD>Date Of Manufacture:<TD>Week: 23, Year: 2015
<TR><TD><TD>Monitor Hardware ID:<TD>Monitor\SHP144A
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>Max. Vertical Size:<TD>17 cm
<TR><TD><TD>Max. Horizontal Size:<TD>29 cm
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Advanced parameters]</I>
<TR><TD><TD CLASS=dn>Input Signal:<TD CLASS=dn>Digital
<TR><TD><TD CLASS=dn>Color Bit Depth:<TD CLASS=dn>8 Bits per Primary Color
<TR><TD><TD CLASS=dn>Digital Video Interface Standard Supported:<TD CLASS=dn>DisplayPort
<TR><TD><TD CLASS=dn>Display Type:<TD CLASS=dn>RGB color
<TR><TD><TD CLASS=dn>Gamma Factor:<TD CLASS=dn>2.20
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[DPMS Modes]</I>
<TR><TD><TD CLASS=dn>Standby:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>Suspend:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>Active Off:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>Standard Colour Space:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>Preferred Timing Mode:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>Default GTF Supported:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>DFP 1.x Compatible:<TD CLASS=dn>Yes
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Supported Video Modes]</I>
<TR><TD><TD CLASS=dn>3200 x 1800<TD CLASS=dn>294 x 165 mm, Pixel Clock 373.25 MHz
<TR><TD><TD CLASS=dn>3200 x 1800<TD CLASS=dn>294 x 165 mm, Pixel Clock 298.60 MHz
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Drives<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>(S)ATA/ATAPI Drives<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>THNSN5512GPUK NVMe TOSHIBA 512GB<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD CLASS=di>Drive Model:<TD CLASS=di>THNSN5512GPUK NVMe TOSHIBA 512GB
<TR><TD><TD>Drive Serial Number:<TD>*Removed*
<TR><TD><TD>Drive Firmware Revision:<TD>5KDA4101
<TR><TD><TD>NVMe Version Supported:<TD>v1.0/1.1
<TR><TD><TD>Drive Capacity:<TD>488,386 MBytes (512 GB)
<TR><TD><TD>Drive Capacity [MB]:<TD>488386
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Capabilities]</I>
<TR><TD><TD>Volatile Write Cache:<TD>Present
<TR><TD><TD>Compare Command:<TD>Not Supported
<TR><TD><TD>Write Uncorrectable Command:<TD>Supported
<TR><TD><TD>Dataset Management:<TD>Supported
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Self-Monitoring, Analysis and Reporting Technology (S.M.A.R.T.)]</I>
<TR><TD><TD>Available Space Below Threshold:<TD>OK
<TR><TD><TD>Temperature Exceeded Critical Threshold:<TD>OK
<TR><TD><TD>Device Reliablity Degraded:<TD>OK
<TR><TD><TD>Media In Read Only Mode:<TD>OK
<TR><TD><TD>Volatile Memory Backup Device Failed:<TD>OK
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>Drive Temperature:<TD>29 °C
<TR><TD><TD>Spare Capacity Available:<TD>100%
<TR><TD><TD>Device Health:<TD>100%
<TR><TD><TD>Power Cycles:<TD>99
<TR><TD><TD>Power On Hours:<TD>70 hours
<TR><TD><TD>Unsafe Shutdowns:<TD>68
<TR><TD><TD>Media Errors:<TD>0
<TR><TD><TD>Total Host Reads:<TD>346 GBytes
<TR><TD><TD>Total Host Writes:<TD>329 GBytes
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Audio<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Kaby Lake-U/Y PCH - High Definition Audio Controller<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD CLASS=di>Audio Adapter:<TD CLASS=di>Intel Kaby Lake-U/Y PCH - High Definition Audio Controller
<TR><TD><TD CLASS=dn>Audio Controller Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D71&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>High Definition Audio Codec:<TD>RealTek
<TR><TD><TD CLASS=dn>Audio Codec Hardware ID:<TD CLASS=dn>HDAUDIO\FUNC_01&amp;VEN_10EC&amp;DEV_0256&amp;SUBSYS_00000000
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Network<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Broadcom BCM15700A2 802.11ac Wireless Network Adapter<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General information]</I>
<TR><TD><TD CLASS=di>Network Card:<TD CLASS=di>Broadcom BCM15700A2 802.11ac Wireless Network Adapter
<TR><TD><TD CLASS=di>Vendor Description:<TD CLASS=di>Microsoft
<TR><TD><TD>MAC Address:<TD>44-1C-XX-XX-XX-XX
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Capabilities]</I>
<TR><TD><TD>Maximum Link Speed:<TD>1751 Mbps
<TR><TD><TD CLASS=dn>Transmit Buffer Size:<TD CLASS=dn>9 Bytes
<TR><TD><TD CLASS=dn>Receive Buffer Size:<TD CLASS=dn>9 Bytes
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_14E4&amp;DEV_43BA&amp;SUBSYS_00241028&amp;REV_01
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Broadcom
<TR><TD><TD>Driver Description:<TD>Dell Wireless 1830 802.11ac
<TR><TD><TD>Driver Provider:<TD>Broadcom
<TR><TD><TD>Driver Version:<TD>1.566.0.0
<TR><TD><TD>Driver Date:<TD>03-Jan-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_14E4&amp;DEV_43BA&amp;SUBSYS_00241028&amp;REV_01\4&amp;28B30D5C&amp;0&amp;00E4
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Ports<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Serial Ports<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Parallel Ports<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>USB<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>USB xHCI Compliant Host Controller<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Root Hub<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port1] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port2] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port3] : Dell Wireless 1830 Bluetooth 4.1 LE<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Device Information]</I>
<TR><TD><TD>Device Manufacturer:<TD>-
<TR><TD><TD>Product Name:<TD>-
<TR><TD><TD>Serial Number:<TD>-
<TR><TD><TD>USB Version Supported:<TD>2.00
<TR><TD><TD>USB Device Speed:<TD>USB 1.1 Full-speed
<TR><TD><TD>Driver Description:<TD>Dell Wireless 1830 Bluetooth 4.1 LE
<TR><TD><TD>Hardware ID:<TD>USB\VID_0A5C&amp;PID_6410
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Broadcom
<TR><TD><TD>Driver Description:<TD>Dell Wireless 1830 Bluetooth 4.1 LE
<TR><TD><TD>Driver Provider:<TD>Broadcom Corporation
<TR><TD><TD>Driver Version:<TD>12.0.1.750
<TR><TD><TD>Driver Date:<TD>22-Sep-2015
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>USB\VID_0A5C&amp;PID_6410\441CA8E26EA0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port4] : USB Input Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Device Information]</I>
<TR><TD><TD>Device Manufacturer:<TD>-
<TR><TD><TD>Product Name:<TD>-
<TR><TD><TD>Serial Number:<TD>-
<TR><TD><TD>USB Version Supported:<TD>2.00
<TR><TD><TD>USB Device Speed:<TD>USB 1.1 Full-speed
<TR><TD><TD>Driver Description:<TD>USB Input Device
<TR><TD><TD>Hardware ID:<TD>USB\VID_04F3&amp;PID_20D0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>(Standard system devices)
<TR><TD><TD>Driver Description:<TD>USB Input Device
<TR><TD><TD>Driver Provider:<TD>Microsoft
<TR><TD><TD>Driver Version:<TD>10.0.14393.0
<TR><TD><TD>Driver Date:<TD>20-Jun-2006
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>USB\VID_04F3&amp;PID_20D0\5&amp;301CB6BA&amp;0&amp;4
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port5] : USB Composite Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Device Information]</I>
<TR><TD><TD>Device Manufacturer:<TD>-
<TR><TD><TD>Product Name:<TD>-
<TR><TD><TD>Serial Number:<TD>-
<TR><TD><TD>USB Version Supported:<TD>2.01
<TR><TD><TD>USB Device Speed:<TD>USB 2.0 High-speed
<TR><TD><TD>Driver Description:<TD>USB Composite Device
<TR><TD><TD>Hardware ID:<TD>USB\VID_0BDA&amp;PID_568B
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>(Standard USB Host Controller)
<TR><TD><TD>Driver Description:<TD>USB Composite Device
<TR><TD><TD>Driver Provider:<TD>Microsoft
<TR><TD><TD>Driver Version:<TD>10.0.14393.0
<TR><TD><TD>Driver Date:<TD>20-Jun-2006
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>USB\VID_0BDA&amp;PID_568B\200901010001
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port6] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port7] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port8] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port9] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port10] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port11] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port12] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port13] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port14] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port15] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port16] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port17] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port18] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Smart Battery<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Battery #0<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Properties]</I>
<TR><TD><TD>Device Name:<TD>DELL TP1GT61
<TR><TD><TD>Manufacturer Name:<TD>SMP
<TR><TD><TD>Serial Number:<TD>3226
<TR><TD><TD>Unique ID:<TD>3226SMPDELL TP1GT61
<TR><TD><TD>Chemistry:<TD>
<TR><TD><TD>Designed Capacity:<TD>59994 mWh
<TR><TD><TD>Full Charged Capacity:<TD>59994 mWh
<TR><TD><TD>Wear Level:<TD>0.0 %
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Current Power Status]</I>
<TR><TD><TD>Power Status:<TD>Discharging 
<TR><TD><TD>Current Capacity:<TD>59994 mWh (100.0 %)
<TR><TD><TD>Current Voltage:<TD>8.554 V
<TR><TD><TD>Discharge Rate:<TD>-13878 mW
</TABLE><BR><BR>
</BODY>
</HTML>
