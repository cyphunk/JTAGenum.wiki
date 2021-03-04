-   _Update 2020-11-28: Added reference to SWD scanning tool_
-   _Update 2020-01-22: Added basic info on SPI dumping_
-   _Update 2019-03-01: Additional BGA handling information_
-   _Update 2018-11-23: Added additional NAND details_
-   _Update 2018-08-27: Added information about RaspberryPi JTAGenum support and minor clarifications_
-   _Update 2018-08-21: Added information about dumping NAND FLASH memory and vendor specific JTAG documents_

# Embedded Analysis 
<br>
<a href="https://hekmek.squimp.com/details/">
<img src="images/heckmeck 21.jpg" alt="Ceramic rendition of
partial memory dump. Photography by Hanna Fuhrmann"></a>
<br>

_Photography of ceramics used in this document were made by [Hanna Fuhrmann](http://hannafuhrmann.net) for the [Hekmek exhibition](http://hekmek.squimp.com/). Making-of and [high resolution images here](https://hekmek.squimp.com/details/). Free for personal use, ask for other purposes_

<br>

- [Introduction](#introduction)
- [Debug Interfaces](#debug-interfaces)
	- [Voltage Levels](#voltage-levels)
	- [Serial](#serial)
		- [Serial Scanning](#serial-scanning)
	- [JTAG](#jtag)
		- [JTAG Scanning](#jtag-scanning)
		- [JTAG Scanning By Hand](#jtag-scanning-by-hand)
		- [Enumerating Instructions](#enumerating-instructions)
- [FLASH Dumping](#flash-dumping)
	- [SPI](#spi)
	- [NOR](#nor)
	- [NAND](#nand)
	- [eMMC/eMCP](#emmcemcp)
	- [Desolder and breakout](#desolder-and-breakout)
		- [TSOP](#tsop)
		- [BGA](#bga)
- [Aesthetic Clues](#aesthetic-clues)
	- [Pads & Connectors](#pads-connectors)
	- [PCB Traces](#pcb-traces)
- [Appendix](#appendix)
	- [Voltage Shifting](#voltage-shifting)
	- [JTAG Software and Cables](#jtag-software-and-cables)
	- [Firmware Analysis](#firmware-analysis)
	- [Entropy](#entropy)
	- [Signatures](#signatures)
	- [Serial Inverted](#serial-inverted)
	- [JTAG OCD test configuration](#jtag-ocd-test-configuration)
- [Vendor JTAG Specifications](#vendor-jtag-specifications)

<br>

This document covers embedded analysis techniques and tools. This is a
resurrection of the [Embedded 
Analysis](http://events.ccc.de/congress/2010/wiki/Embedded_Analysis) node from
the 27c3 with a few new techniques and observations added. Please feel free to
contribute and edit religiously. The document is sectioned into finding Serial
and JTAG debug interfaces which provides general techniques that may be modified
to find additional interfaces, examining the aesthetics of the target for clues
that indicate points to look for interfaces or how to narrow the search space
and dumping memory.


<br>
<br>



## Introduction
<br>

> _All non-trivial abstractions to some degree are leaky_  
> -- [Joel on Software](http://www.joelonsoftware.com/articles/LeakyAbstractions.html)

This rule, generally applied in software development, is also relevant to
hardware security, especially embedded security. Consider the abstraction layers
between different fields of development that go into making a single device.

-   Chip/ASIC designers
-   PCB/layout designers
-   Embedded software developers

Each field may require different debug interfaces. Each bring their own nuances
and common design practices that influence the physical layout and look of the
device. The aesthetics give clues as to interesting demarcation points between
the layers to look at. For example, consider a security specification that
requires a certain secure chip be placed under a layer of epoxy. The purpose of
the epoxy is to make the pins of the chip difficult to probe and to make it
difficult to remove. However, in the following example, you see a chip placed
under epoxy but whose contacts are exposed through vias found on the bottom side
of the PCB, making this measure near-moot.

| ![](images/a_top_detail.jpg) | ![](images/a_bottom_detail.jpg) |
|:----------------------------:|:-------------------------------:|
|            _top_             |            _bottom_             | 

Apart from a interface left mistakenly exposed in the design some interfaces
are left intentionally for failure analysis when a broken devices returns from
the field. These many interfaces might remain in the board design until some
time has past, in the order of years. In the best case debug interfaces, pads,
vias, traces, are removed after this time has passed and reliability of the
specific hardware design has proven itself enough that the designers feel
comfortable removing the interfaces in later board revisions. (E.g. Amazon's
Echo had JTAG and a SD interface that was removed many years later in revision
3.) In the worst case, and more often then not, the existence of the interface
gets lost in an abstraction layer and remains. Further, there seems to
not-enough cost-to-benefit understanding of repair-ability vs security. Oddly,
to this day (late 2018), there is an very odd silence in the room when you
suggest to a design firm to write down an upper threshold of the number of
devices that could ever possibly brick in the field, suggesting that you (or
your client) are prepared to cover the cost if they just remove the damn JTAG.

I digress.

This is a living document intended to provide a reference on embedded device
security analysis, from the hardware design, exposing debug interfaces wherever
they be and dumping memories where they lay, with some foray into firmware
examination. 

**License** 

Except for a copyright on the ceramic photographs made by [Hanna
Fuhrmann](http://hannafuhrmann.net), there is no copyright on this text or its
content and you are welcome to contribute to, or cut+paste for any commercial or
non-commercial use, with or without attribution. The authors and contributors
only ask that you remember us fondly when we are old and poor. Also, if you do
wish to use the ceramic photographs for something other than personal use feel
free to ask ([hi-res here](https://hekmek.squimp.com/details/)). 

<br>
<br>



## Debug Interfaces
<br>
<a href="https://hekmek.squimp.com/details/"><img src="images/_MG_8990.jpg"></a>

### Voltage Levels

Many of the tools and techniques discussed herein use a microcontroller to
communicate with a targets pins. It is important that both (microcontroller and
target) use compatible voltage levels. For example, if the tool you choose is
Arduino based these are typically working at 5v with some offering 3.3v.
Raspberry Pi's GPIO drive at 3.3v. If the target interface you are searching for
or the target memory chip you are dumping operates at 1.8v you will need to
place voltage shifters between your tool and target pins. Options for voltage
compatibility are discussed in the [Voltage Shifting](#voltage-shifting)
Appendix in greater detail.



### Serial

If you think about serial and embedded devices the first thing that comes to
mind is probably a serial console on home routers. Such consoles might provide
means to configure and debug the device. But serial is used for much more. You
will find serial used between a baseband processor and the primary CPU to send
AT modem commands. It might be used to programming the memory of a
micro-controller or DSP, and much more.

Often when a serial console is intentionally left on the target board you will
find it on 4 pins or pads found next to each other in a row (Gnd, RX, TX, VCC).
There is likely no surer way to excite a security analyst that including 4
contact points in one row on a board. Both RX and TX pins in HIGH VCC when left
idling. The reverse is true, in the less common inverted Serial mode, with both
being in LOW VCC (0v).

When looking for Serial manually you will usually want to first see if there is
an active serial console where information may be printed during boot. Checking
for this usually means choosing a common console baud rate such as 115200 and
checking each candidate contact point on your target with the RX pin of your
serial cable. Remember to restart the device every once in a while. Devices that
print information during initialization may not be as active, if at all, after
the device is fully initialized. Also, consider the expected serial voltage of
your target and be sure the USB to Serial converter you are using communicates
at this voltage.

#### Serial Scanning
<img src="images/scanning.png">

RS232enum ([code](http://github.com/cyphunk/RS232enum)) is a Arduino based
program that can be used to scan and find serial on 30+ pins, vias
(through-holes) and pads. First you should determine the set of pins to scan.
Checking the voltage level of all possible target pins, pads and vias can help
reduce the set. Serial will be commonly found at +/- 3.3v, 5v and sometimes +/-
12v VCC. 3.3v is a very common TTL level found in embedded electronics so this
characteristic in itself does not indicate serial. To scan the pins you will
connect an Arduino with the RS232enum sketch to the target set of pins so make
sure your Arduino I/O supports the same voltage as your target pins (see
[Voltage Shifting](#voltage-shifting) Appendix). Connect your Arduino to the
target pins and load the sketch onto your Arduino and then open a serial console
at 115200 buad.

There are 3 basic scans that will be run:

**Passive Parallel**

Passively monitor all attached pins/vias/pads for 4 seconds. When the state (1
or 0) changes print "active" pins to the console. Note: active pins might
indicate an RX pin or it might indicate some other interface. Example output
below shows activity but not enough to indicate serial:

     -> passive_parallel_scan(4000000)
        PIN35=1  PIN27=1  PIN29=1  PIN31=0  PIN33=1  PIN33=0  PIN33=1  
        PIN33=0  PIN33=1  PIN33=0

**Active Parallel**

For each pin the code will choose one as candidate TX pin and send a wake-up
signal (such as a carriage return ``0x0A`` ``\n``) at various baud rates. Pins
that show activity accurately indicate the RX and TX serial pin. Below is
example results showing potential serial activity when a ``0x0A`` is sent at
baud 115200 with TX set to PIN33 with active output showing on pin PIN27
indicating it likely the RX pin:

     -> active_parallel_scan(4000000)
        baud: 9600
        0x0A -> PIN35:	PIN33=1
        0x0A -> PIN27:	PIN40=1
        0x0A -> PIN37:	PIN27=0  PIN40=0  PIN27=1
        [...]
        baud: 38400
        0x0A -> PIN35:	PIN40=0
        0x41 -> PIN35:	PIN40=0
        0x41 -> PIN27:	PIN40=1
        0x41 -> PIN37:	PIN40=0  PIN27=1
        [...]
        baud: 115200
        0x0A -> PIN33:	PIN27=1  PIN27=0  PIN40=1  PIN27=1  PIN27=0  
        PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  
        PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  
        PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1 
        PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0   
        PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1
        PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  
        PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1 
        PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  
        PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  
        PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  
        PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1  
        PIN27=0  PIN27=1  PIN27=0  PIN27=1  PIN27=0  PIN27=1
        [...]

**Active Per-Pin**

This is similar to Active Parallel except that each RX pin is checked
individually. Example output shows likely serial (TX=PIN33, RX=PIN27):

     -> active_per_pin_scan(4000000)
        tx:PIN35 rx:PIN27 baud:9600
        0x0A -> PIN35:	PIN27=1  PIN27=0 PIN27=1  PIN27=0  PIN27=1  
        PIN27=0  PIN27=1 PIN27=0
        [...]

When an active pin(s) is found, connect a serial cable to explore further. It is
useful to have an RS232 to USB breakout cable or board. Be sure to have one that
operates at your targets voltage (e.g. 3.3v or 5v and some are switchable).

### JTAG
<br>
<img src="images/jtag_onedge.jpg">

JTAG can be used to debug running software, check the health of solder joints,
check connectivity between IC's and checking or setting the state of pins on a
JTAG enabled IC. JTAG IC's can be chained together so that one bus (set of pins)
can be used for all of them. There are 4 pins required. TDI (input) TDO (output)
TMS (state machine) TCK (clock). TDI and TMS require a pull-up resistor between
1k and 10k. More commonly 4.7k is used and if you find such resistors on your
board these and neighboring contact points are good places to start scanning.

**How it works**

JTAG has 4 required lines. TMS, TCK, TDI, TDO. A 5th TRST is optional. JTAG has
a state machine called the TAP. The JTAG TAP has very simple logic that controls
what "register" is active between TDI and TDO (input/output). The JTAG spec
defines that by default the IDCODE or BYPASS register will be between input and
output. The TCK/clock line shifts bits out of the current register like a shift
register or FIFO buffer. To change the register between TDI and TDO the TMS pin
is used. The TMS pin controls the TAP. Finally, the optional TRST line resets
the TAP when toggled.

| ![](images/jtag_2.png) | ![](images/jtag_3.png) | ![](images/jtag_4.png) |
|:----------------------:|:----------------------:|:----------------------:|
| The JTAG registers and lines (pins) | Input line | Output line |
| ![](images/jtag_5.png) | ![](images/jtag_6.png) | ![](images/jtag_8.png) |
| Clock line | State machine line | Provided the ID register (IDCODE) is the default on reset we only need to toggle TCK and read the output on TDO |
| ![](images/jtag_9.png) | ![](images/jtag_11.png) | ![](images/jtag_13.png) |
| The Boundary-Scan register can be used to check the state of pins and internal registers (defined in the target chips BSDL file) | If we provide input on TDI we can also set the state of pins and internal registers of the boundary scan, in addition to reading current state | The TMS line is important for being able to switch between different registers. |
| ![](images/jtag_14.png) | ![](images/jtag_16.png) | <!-- --> |
| Hence, the reasoning behind the 4 JTAG lines | Several JTAG enabled chips can be chained together on the same lines. In this example the first is set to access the Boundary Scan register, and the second is set in BYPASS mode | <!-- --> |

#### JTAG Scanning
<br>
<img src="images/jtagenum_on_router.jpg" alt="Scanning pins on target">

JTAG scanning tools assume that the target chip(s) are in one of two possible
default states. Either the IDCODE state or BYPASS state. In the ``IDCODE`` state
the chips IDCODE register will be the default register attached to the TDO pin
(output). So if you were to monitor the TDO line and clock the chip (TCK) 32
times you should see a valid IDCODE on the output. In the ``BYPASS`` state the
BYPASS register will be set between TDI and TDO. In this mode you can clock
(TCK) into the chip (TDI) a known bit pattern and check for it on the output
(TDO). The scanning tool you choose will likely attempt these possible states,
or attempt to place a chip into one of these states (through use of the TMS
line) with every possible pin combination you connect.


**Scanning Tools**

<table border=0>
<tr><th>Tool</th><th>Links</th><th>Platform</th>
    <th>Pin&nbsp;max</th><th>Voltages</th></tr>
<tr style="background-color: #f6f8fa; color:#000;">
    <td>JTAGenum</td>
    <td><a href=http://github.com/cyphunk/JTAGenum>code/docs</a></td>
    <td>C Arduino RaspberryPi Odroid-X4U</td>
    <td>13&nbsp;to&nbsp;46</td>
    <td>5, 3.3v, (experimental 1.8v)</td></tr>
    <tr><td colspan=5>Dumb and simple. Number of pins dependent on Arduino (Teensy++ for 46) or RaspberryPi (26 by default). Arduino's available in 3.3v or 5v versions. RaspberryPi 3.3v. Odroid X4U for 1.8v. Or see <a href=#voltage-shifting>Voltage Shifting</a> Appendix for voltage level shift configurations</td></tr>
<tr style="background-color: #f6f8fa; color:#000;">
    <td>SWDscan and JTAGscan</td>
    <td><a href=https://github.com/szymonh/SWDscan>SWDscan code/docs</a> <a href=https://github.com/szymonh/JTAGscan>JTAGscan code/docs</a></td>
    <td>C Arduino SWD finder and JTAG finder</td>
    <td>13&nbsp;to&nbsp;46</td>
    <td>5, 3.3v</td></tr>
    <tr><td colspan=5>SWD scanning but also the JTAG scanner using logic similar to Jtagulator</td></tr>
<tr style="background-color: #f6f8fa; color:#000;">
    <td>JTAGulator</td>
    <td><a href=http://www.grandideastudio.com/portfolio/jtagulator/>code/docs</a></td>
    <td>Parallax</td>
    <td>24</td>
    <td>1.2v, 1.8v, 2.5, 3.3v</td></tr>
    <tr><td colspan=5>Board is designed for this task and provides support for low voltages without requiring voltage shifters</td></tr>
<tr style="background-color: #f6f8fa; color:#000;">
    <td>JTAG Finder</td>
    <td><a href=http://www.c3a.de/wiki/index.php/JTAG_Finder>code/docs</a></td>
    <td>AVR microcontroller</td>
    <td>13 to 46</td>
    <td>5v, 3.3v</td></tr>
    <tr><td colspan=5>This was one of the first (if not the) JTAG scanners. People that don't care for Arduino may prefer this solution. Same voltage considerations required as with JTAGEnum.</td></tr>
<tr style="background-color: #f6f8fa; color:#000;">
    <td>Commercial Products</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td></tr>
    <tr><td colspan=5>There are various commercial WYSIWYG GUI products that now offer JTAG scanning functionality such as MiracleBox, JTAGfinder, EasyJtag. Most of these are designed for specific targets, most of which are phones. For other targets these products add an abstraction layer you will have to traverse if you want to actually connect to the JTAG port of your target. They can still be used to find the JTAG pins on unsupported targets and provide the targets IDCODE.</td></tr>
</table>

#### JTAG Scanning By Hand

Apart from the default JTAG state requirements that help guide automated
scanning, electrical requirements for the pins can be used to determine the JTAG
pin layout by hand, at best, or at least help determine which pins are likely to
contain JTAG allowing a reduction of the total set targeted for scanning.
Therefore understanding how to find JTAG by hand can also assist in the setup
for automated scanning.

Certain JTAG pins must have a default HIGH or LOW state. This is important so
that when nothing is happening on the bus, and the JTAG TAP state machine should
be idling, that the natural electrical fluctuation of pins left floating do not
confuse the state machine. For example, if the TMS pin that determines the state
of the JTAG TAP and the TDI and TCK pins are all floating somewhere between HIGH
and LOW there is a slight chance that the chip could be inadvertently be placed
into a state that interrupts the normal operation of the system. To avoid this
pins are set into a default state which is facilitated using a pull-up or
pull-down resistor to the pins line (pull up means resistor connected to pin and
VCC, pull down means resistor connected to pin and ground). Nearly all
specifications recommend using resistors between 1k and 10k with many found
implementations using 4.7k or 10k. The common pull-up/pull-down recommendations
are given below. These are based on
[ARM](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0517b/Cjaeccji.html)
recommendations and you can find additional specifications from other vendors in
the [Vendor JTAG Specifications](#vendor-jtag-specifications) Appendix.

-   TCK - pull down LOW (recommended)
-   TDI - pull up HIGH (recommended)
-   TDO - pull up HIGH (recommended)
-   TMS - pull up HIGH (required)
-   TRST (optional) - pull up HIGH (required)

You can measure if a pin has a pull down by checking the level of resistance
(using a multimeter) between a target pin and ground. Ground is common and can
be found on metallic plates over chips or even the metal of a device's case. To
determine pull up resistance you will need to determine the VCC line of the chip
first. In fact, you may need to find the VCC Vref line typically found among
your target JTAG set of pins. This sounds harder than it is in practice.

To find the Vref line you will want to find all the pins of your target set that
are in the default HIGH state when the device is on. What voltage is HIGH? 3.3v
and 1.8v are decent assumptions. As a rule of thumb though the HIGH voltage will
have at least 3 pins in this state as 3 of the JTAG lines are required to be in
this state. If the JTAG port includes a Vref pin that would mean 4 pins in HIGH
state would be found. To find the Vref pin choose a pin as the Vref candidate
from the set of HIGH pins and measure the resistance between it and the other
pins. Do this for each candidate. Vref will be the pin where the other pins in
the set hold a common resistance value to it in a range between 1k to 10k. (Warning: this technique to find the Vref/Vcc pin has worked for me as much as it has failed.)

In the process of determining the Vref pin you will have now removed that pin 
from the possible candidate pins that could be TDI, TMS or TMS (by default HIGH). Later we will use what we understand of JTAG's
default states (IDCODE or BYPASS) to define them more accurately but for now
let's move to finding the TCK pin with a default state of LOW. To find the TCK pin measure the resistance to
ground of all pins at or near 0v during normal device operation. Ideally, you
will find one pin with a value between 1k and 10k. If this is not what you find, perhaps the processing of checking helped remove some pins as TCK candidates. For example LOW pins whose resistance to GND is low (under 200k) or very high (over 1M).

To "find" JTAG now we can use a common JTAG cable and connect only the required
lines based that are determined by which default TAP state (IDCODE or BYPASS) we
are testing first. Assuming the chip is in the IDCODE state, meaning the IDCODE
register is already attached to TDO, we only need to know the TDO line and TCK
line, ignoring the other pins. Assuming your search resulted in only one TCK candidate line testing is easy as with TCK know you only need to find a single pin, TDO.  Now you
can manually connect the TDO line of your JTAG cable to each of the 3 HIGH
default lines from before. Connect each and execute your JTAG software (OpenOCD
for ARM, MIPS targets) and attempt each line.

If your target chip is in the BYPASS state by default finding JTAG will require
determining the TDI line in addition to the TCK and TDO lines. If we started
with 4 HIGH lines and 1 LOW line, and we already determined 1 of the HIGH's to
be Vref, and we know the LOW is TCK and the 3 remaining HIGH must contain TDI
and TDO lines. In this scenario you will have to try 6 different arrangements
for TDI and TDO to find JTAG. You will also not be able to use common JTAG
software and may need to use JTAG scanning software to send a predetermined
pattern through the BYPASS register. (or, perhaps someone can whip up an OpenOCD
script)

#### Enumerating Instructions

In its most primal form JTAG provides very basic functions such as reading the
IDCODE and checking the Boundary scan register. But many chips provide
additional functionality including debugging code running on the chip (On Chip
Debugging). If you are lucky a BSDL file (Boundary Scan Definition Language) can
be found for your target which defines most of the known OCD instructions. But
more often than not the instructions are not documented. In-fact it is so common
that some chip analysts have mistaken hidden instructions as evidence of a
hidden [chinese
backdoor](http://deadhacker.com/2012/06/08/backdoor-silicon-fud/). But there are
ways, when you have time and patience, to deduce instruction functionality
through educated brute force.

At the 26c3 Felix Domke "tmbinc" describe how to use telepathic examination of
the Instruction Register to determine higher level JTAG functionality (lecture
[video](http://media.ccc.de/browse/congress/2009/26c3-3670-en-blackbox_jtag_reverse_engineering.html),
[paper](http://events.ccc.de/congress/2009/Fahrplan/attachments/1435_JTAG.pdf) /
[cache](http://cyphunk.files.wordpress.com/2010/02/blackbox-jtag-reverse-engineering-tmbinc.pdf)).
In his case he used this to find an undocumented bus. JTAGenum provides some
basic functionality for enumerating the Instruction Register. This is not a
passive technique. In the source repository, you will also find [OpenOCD
scripts](http://github.com/cyphunk/JTAGenum) to enumerate instructions.

<br>
<br>



## FLASH Dumping
<br>
<img src="images/_MG_9597.jpg">

FLASH memory come in various forms. SPI, NOR, NAND and eMMC are common types. Each
come in TSOP or BGA packaging.

-   SPI FLASH is access through a serial interface with a few pins
-   NOR is simple and has separate pins where address is supplied and pins where 
    data comes out. The pin count can be up to 46 pins. The pin map can differ
	between chip vendor.
-   NAND has 8 or 16 pins that both address input and data output are
    multiplexed across using a protocol. The pin maps for both BGA and TSOP are 
	pretty standard across vendors.
-   eMMC is basically NAND inside but includes a controller results in the 
    interface operating like an SD card with 4 to 11 pins required. The BGA pin 
    map is standard across vendors depending on the BGA package size.

The process of dumping memory will involve removing the chip from the board. In
some cases such as with SPI and in some situations with eMMC it may be possible
to dump in place (aka ISP). When removing the chip you will place it in a 
breakout board in order to connect to a reader. All of this will be covered in
the following sections.

### SPI

SPI FLASH memory has a simple serial interface that can be dumped using the 
Flashrom.org software and a RaspberryPi. The memory can be dumped with chip 
remaining in place but target device off, with power provided from the 
Raspberry Pi. Alternatively if issues persist remove the chip from target and 
connect directly to RaspberryPi.

Common SPI FLASH pins:

<a href=images/SPI_FLASH_pins.png><img src=images/SPI_FLASH_pins.png width=300></a>

You may first check that Flashrom.org software supports your target chip by 
reviewing the [Support Hardware list](https://flashrom.org/Supported_hardware).
If your chip is not supported it still may be possible to dump the chip by 
modifying the code or using a similar target chip. 

Connect SPI pins to the [Raspberry Pi pins](https://pinout.xyz):

* 25 GND
* 24 /CS CE   
* 23 SCK   
* 17 VCC+HOLD+WP  
* 21 MISO = master in = slave out ("so/do" of target)  
* 19 MOSI = master out = slave in ("si/di" of target)

Be sure the Raspberry Pi with SPI enabled using either ``raspi-config`` or making certain in ``/boot/config.txt`` contains ``dtparam=spi=on``.

On the Raspberry Pi install flashrom either from 
[sources](https://github.com/flashrom/flashrom) or apt-get.

Execute:

	flashrom -p linux_spi:dev=/dev/spidev0.0,spispeed=1000
	or
	flashrom -p linux_spi:dev=/dev/spidev0.0,spispeed=1000 \
          -r dump.bin -V -o log.file2 \
          -c MX25L3206E/MX25L3208E

Setting ``spispeed=1000`` is for 1Mhz. Lower if having issues. If you are using voltage stepping up or down it may be important to slow this value down. Take several dumps and compare their output. Also pay attention to voltage drop messages in RPi dmesg. Be sure you are giving RPi enough power.

### NOR

NOR uses a separate address and data bus (separate address and data pins) to
access memory. The [Parallel Flash Dumper
code](http://github.com/cyphunk/ParallelFLASHDumper), loaded onto an Arduino or
compiled on a Raspberry Pi, is used to dump the memory to the serial console at
115200 baud.

The following breadboard layout shows (made with
[Fritzing](http://fritzing.org),
[sketch/source](http://github.com/cyphunk/ParallelFLASHDumper/blob/master/ParallelFLASHDumper.fz))
an Arduino board connected to a FLASH chip with 23 address pins and 16 data
pins. The setup using a Raspberry Pi would be similar. Shift registers are used
to take one line of the Arduino and turn it into 23 address lines (serial to
parallel shift registers) and take the 16 data lines and convert it back into
bytes sent across another Arduino line (parallel to serial shift registers). To
desolder and remove a TSOP FLASH chip from your target [see this
video](http://vimeo.com/11699576).

<table>
<td><a href=images/ParallelFLASHDumper.fz.png><img src=images/ParallelFLASHDumper.fz.png></a></td>
<td><a href=images/flash_dump_example.jpg><img src=images/flash_dump_example.jpg></a></td>
</table>

The code might need to be modified depending on the order and specifics of the
state pins for your target FLASH chip. The following image shows the order and
state for a Spansion FLASH chip. The minimum timing specifications (tRC, tACC,
etc) are not important. What is important to note is that, in this example,
RESET# and WE# are pulled high first, the the address is sent, then CE# and OE#
are pulled low, then data is read.

![](images/FLASH_readtiming.png)

You will also need to know where the address, data and state pins are on the
chip. Likewise this is found in the datasheet.

![](images/FLASH_pinfootprint.png)

### NAND

Unlike NOR where address and data have different pin sets, NAND has either 8 or
16 pins that both address and data share. To multiplex these pins the standard
ONFI NAND protocol is utilized. The Arduino based
[NANDDump](https://github.com/cyphunk/NANDDump) can be used to dump NAND memory.
I have not had a chance yet to provide a more friendly introduction to dumping
NAND but please feel free to contact me for help.

Briefly, determine first target chip bus width, package type and pin spacing,
voltage:

<table>
 <tr><td colspan=2><b>Example details from datasheet:</b></td></tr>
 <tr>
  <td width=50%><a href=images/nand_partnumber.png><img src=images/nand_partnumber.png width=300></a>
  Example part number information</td>
  <td><a href=images/nand_partnumber_size.png><img src=images/nand_partnumber_size.png width=300></a>
  Memory size</td>
 </tr>
 <tr>
  <td><a href=images/nand_partnumber_buswidth.png><img src=images/nand_partnumber_buswidth.png width=300></a>
  Bus width (8x or 16x)</td>
  <td><a href=images/nand_partnumber_voltage.png><img src=images/nand_partnumber_voltage.png width=300></a>
  Voltage</td>
 </tr>
 <tr>
  <td><a href=images/nand_partnumber_package.png><img src="images/nand_partnumber_package.png" width=300></a>
  Package type (e.g. BGA, TSOP)</td>
  <td><a href=images/nand_footprint_tsop8and16bit.png><img src="images/nand_footprint_tsop8and16bit.png" width=300></a>
  TSOP x8 & x16 width pin map</td>
 </tr>
 <tr>
  <td><a href=images/nand_footprint_tsopmm.png><img src="images/nand_footprint_tsopmm.png" width=300></a>
  TSOP spacing diagram</td>
  <td><a href=images/nand_footprint_tsopmm_.png><img src="images/nand_footprint_tsopmm_.png" width=300></a>
  TSOP spacing diagram</td>
 </tr>
 <tr><td colspan=2><b>Electrical comparison to reveal unknown pin map</b><br>NAND footprints are standard for TSOP and BGA.<br>Mapping the resistance of a pin to ground gives a map that can be compared with x8 and x16 width pin maps to figure out the pin map without datasheet. TSOP example shown:</td></tr>
 <tr>
  <td><a href=images/flash_redocument_2.png><img src="images/flash_redocument_2.png" width=300></a>
  Comparison to x16 bus width does not match</td>
  <td><a href=images/flash_redocument_3.png><img src="images/flash_redocument_3.png" width=300></a>
  Comparison to x8 bus width matches</td>
 </tr>
 <tr>
  <td><a href=images/flash_redocument_4.png><img src="images/flash_redocument_4.png" width=300></a>
  Additionally confirmed Not Connect pins visually</td>
  <td></td>
 </tr>
 <tr><td colspan=2><b>BGA datasheet examples details for standard x8 and x16 bus pin map:</b></td></tr>
 <tr>
  <td><a href=images/nand_footprint_vfbga8bit.png><img src="images/nand_footprint_vfbga8bit.png" width=300></a>
  BGA standard NAND x8 pin map</td>
  <td><a href=images/nand_footprint_vfbga16bit.png><img src="images/nand_footprint_vfbga16bit.png" width=300></a>
  BGA standard NAND x16 pin map</td>
 </tr>
 <tr><td colspan=2>BGA example for ball spacing. Both shown here are 0.8mm. This dictates that a 0.8mm BGA breakout with a grid of at least 8 x 7 (can ignore the corner pins as the pin map above shows those pins are not relevant for I/O)</td></tr>
 <tr>
  <td><a href=images/nand_footprint_vfbgamm.png><img src="images/nand_footprint_vfbgamm.png" width=300></a>
  BGA spacing example 1</td>
  <td><a href=images/nand_footprint_vfbgamm_2.png><img src="images/nand_footprint_vfbgamm_2.png" width=300></a>
  BGA spacing example 2</td>
 </tr>
</table>

Later when troubleshooting code, know that you can communicate with the chip as
slowly as you like. Most hardware designers want to read and write to memory as
fast as possible so the timing requirement markings found in the datasheets
read/write diagrams determine the maximum rates. For example the tACC marking
the diagram below is 10ns which means that after sending the address the data
will be ready after 10 nanoseconds. For our purposes of reading memory out,
quite slowly in comparison, we can ignore all of these timing markings.

![](images/FLASH_readtiming.png)

To be certain this assumption is correct, quickly look over the timing
specification table in the datasheet (that clarifies what "tACC" means) and
confirm that all values specify the minimum amount of time to wait, and that
none specify a maximum time.

### eMMC/eMCP

Increasingly more devices are using eMMC memory. This is basically NAND memory
with the memory controller integrated into the chip. eMMC can be thought of as
an SD card as they share protocol and required pins. eMCP is similar but this
adds RAM as well with its own pins for RAM which can be ignored.

_todo: include images of common footprints for different BGA package sizes.
Describe how to use an SD card, SD reader and tools such as the Riffbox._

### Desolder and breakout

#### TSOP

I will at some point write this up but the method for TSOP desoldering is rather
simple. You can use a heat gun if you like but the simplest method is to just
add gobs of solder to both sides of the chip so that when you heat up the solder
one side can be lifted off the board. This process is easy to see in this video:

<a href=http://vimeo.com/11699576>
<img src=images/tsop_desolder.png  width=400><br>
http://vimeo.com/11699576</a>

Once you have the chip out of the board you will clean the solder off of the
pins with solder wick and then place it into a breakout board. The breakout
board you use needs to match the width of the chip and the spacing between the
pins (0.5mm, 0.8mm). Here are some boards I've used:

**Breakout Boards**

-   [Conrad](https://www.conrad.de/de/conrad-components-su520911-smd-adapter-epoxyd-l-x-b-725-mm-x-725-mm-35-m-rastermass-040-mm-050-mm-050-mm-065-531413.html) SMD-Adapter multiboard 0.40 0.50 0.50 0.65 0.80 1.27 mm. Also search for "pcb smd"
-   [Distrelec](https://www.distrelec.de/search?q=prototyping+board) "Prototyping Boards" of various sizes
-   [microcontrollershop](https://microcontrollershop.com/default.php?cPath=455_458) boards of various sizes
-   [Reichelt](https://www.reichelt.com/de/de/de/en/smd-laborkarte-epoxyd-smd-tsop-i-ii-re-900-p34781.html?r=1) "SMD-Laborkarte" "SMD-TSOP" 0.4mm 0.5 0.65 0.8 1.27 multiadapter also see their whole list of [Laborkarte SMD-Adapter](https://www.reichelt.com/de/de/Laborkarten/2/index.html?ACTION=2&LA=3&GROUP=C94&GROUPID=7787&START=0&OFFSET=16&SHOW=1) boards

An exhaustive list of alternative options and methods can be found in this older
document [MemoryBreakouts.pdf](documents/MemoryBreakouts.pdf)

#### BGA

A BGA chip can be extracted with a heat gun, hot air station, rework station or
IR rework station. These can reasonable cost between 20 for a basic adjustable
heat gun to 800. Heat is applied to the location of the chip until the chip can
be tapped out of place. From experience the most valuable _upgrade_ to be  had
over basic heat gun is adding and using a preheat plate. Many rework stations
come with a preheat plate or one can be purchased separately or self-made with a
ceramic tile (see [minute 13:41](https://youtu.be/vvzWaVvB908?t=821) for Ben
Krasnow's self-made plate). A preheat plate helps reduce the chance a trace is
pulled from the PCB in the process, or that the target chip is destroyed. Before
applying heat directly to chip the entire board or target is placed over the
preheat plate and brought to a temperature below the point of melting solder
(180&deg;C 370&deg;F) and after this heat is then applied directly to chip area
to melt the solder. Some rework stations come with temperature measurement 
sensors but having a inexpensive IR Thermometer can be helpful.

<a href=https://youtu.be/XRYkZTIbvUA>
<img src=images/youtube_bga_desolder.jpg  width=400><br>
https://youtu.be/XRYkZTIbvUA</a>


Once the chip is removed from target it should be cleaned of solder and residue
using solder wick and flux, and then further cleaned with alcohol. The clean 
chip can be prepared for placement into a breakout board.

The breakout board chosen needs to match the physical properties of the chip. So
if the targets chip has pads that are 0.8mm spaced apart then a breakout board
with this spacing should be acquired. The breakout board should also support the
footprint of the target chip. E.g. for a NAND chip that is 11 x 9 pins the 
breakout board should have the same grid. It may be possible to reduce the
total grid size of some of the outer rows on the target chip are not required.
E.g. FBGA NAND only has active pins in the center which reduces the total 
grid required down to 8 x 6. A list of locations you can purchase breakouts can
be found in the **Breakout Boards** [TSOP](#TSOP) section above. 

To prepare the chip for placement into a breakout board BGA balls can 
be pushed into place by hand and needle using some flux paste to hold them in 
place and a magnifying light if available. See this image for more detailed 
instructions:

<a href="images/bga_reball_chipsolderprep_notes.JPG">
<img src="images/bga_reball_chipsolderprep_notes.JPG"></a>

Alternatively the breakout board could be prepaired first rather than preparing
the chip. To avoid BGA balls moving out of place place the airflow of the heat 
gun to the lowest possible setting or heat the chip or breakout board from the
back-side.

<a href="images/bga_reball_DSC06702.JPG">
<img src="images/bga_reball_DSC06702.JPG" width=250></a>
<a href="images/bga_reball_DSC06707.JPG">
<img src="images/bga_reball_DSC06707.JPG" width=250></a>

**Additional Resources**
-   [Stackexchange thread](https://electronics.stackexchange.com/questions/26116/safe-temperature-for-desoldering-smd-components-w-hot-air-rework-gun) on SMD rework temperatures
-   [Mikrocontroller thread](https://www.mikrocontroller.net/topic/134157) 
2009 (German) on rework stations and desoldering BGA chips ([archive](https://web.archive.org/web/20160324032309/https://www.mikrocontroller.net/topic/134157))
-   [~20EU Tacklife T04](https://duckduckgo.com/?q=Tacklife+It+T04+Laser+Infrared&t=ffab&iax=videos&ia=videos) IR thermometer 
-   [~800EU AOYUE Int710](https://duckduckgo.com/?q=AOYUE+Int710&t=brave&iax=videos&ia=videos) IR rework station with preheat plate and foot peddle is nice but not necessary
-   [~300EU PUHUI T870A](https://duckduckgo.com/?q=T870A&t=brave&iax=videos&ia=videos) IR rework station with preheat plate is a good value
-   [~150EU AOYUE Int968](https://duckduckgo.com/?q=AOYUE+Int968&t=brave&iax=videos&ia=videos) hot air soldering station (no preheat) is a very good value but you will have to get a preheat plate seperately (see [minute 13:41](https://youtu.be/vvzWaVvB908?t=821) for Ben Krasnow's self-made plate) or preheat around the target using the heat gun placed at a further distance from target before switching to directed heat on target chip.
<br>
<br>



## Aesthetic Clues

### Pads & Connectors

Additional clues can be found with a discerning eye toward the aesthetics of the
layout and seemingly quaint elements of the target. Particular attention should
be given to the style and cluster of pads/vias/pins and markings for missing
connections. For instance, pads which have slight indentations perhaps indicate
that they were used in a [bed of nails](images/bed_of_nails_tester_cs.jpg)
tester commonly used for automated quality assurance testing during
manufacturing. If a small set of vias have solder left on them while others do
not it is an indication that 1. they are related to each other 2. they are
likely used for some form of testing or debugging.

<table><tr><th colspan=3>Missing connectors</th></tr>
<tr><td width=33%><a href=imsages/h_rj45.png><img src="images/h_rj45.png"></a></td>
<td width=33%><a href=images/h_desoldered_top_pcb_sm.jpg><img src="images/h_desoldered_top_pcb_sm.jpg"></a></td>
<td width=33%><a href=images/h_sd.jpg><img src="images/h_sd.jpg"></a></td></tr>
<tr><td>RJ45 connector</td>
<td>FLASH socket</td>
<td>SD slot</td></tr>
</table>

<table><tr><th colspan=4>Vias, Pad Styles</th></tr>
<tr><td width=25%><a href=images/h_type_pad.png><img src="images/h_type_pad.png"></a></td>
<td width=25%><a href=images/h_type_rfheat.png><img src="images/h_type_rfheat.png"></a></td>
<td width=25%><a href=images/h_type_hiddenvia.png><img src="images/h_type_hiddenvia.png"></a></td>
<td width=25%><a href=images/h_type_alignmentmarking.png><img src="images/h_type_alignmentmarking.png"></a></td></tr>
<tr><td>Non-ground and ground pads</td>
<td>Large cluster of ground vias typically for RF areas of PCB</td>
<td>Hidden vias. If you scrape away the enamel you can use them</td>
<td>Alignment markings for automated placement machines</td></tr>
</table>

### PCB Traces

Traces on the PCB of the target between various components may provide clues as
to the purpose of pins or pin sets. For example in [this video
tutorial](https://www.youtube.com/watch?v=9AfArfgJHsk) an aesthetic clue
provided in the form of some pads having solder already, in addition to tracing,
leads to determining the JTAG header cluster.

Typically an image editor that supports layers such as GIMP or Photoshop are
used to trace lines between layers. Images are taken of top and bottom of the
target board and then aligned in the image editor. For example the "Handle
Transform Tool" in GIMP makes aligning easy. Some years ago we wrote the tool
[DePCB](http://github.com/unixdj/depcb) specifically for the purpose of manually
tracing but for most tasks GIMP or Photoshop will suffice.

| top                            | bottom                            |
| ------------------------------ | --------------------------------- |
| ![](images/depcb_test_top.png) | ![](images/depcb_test_bottom.png) | 

<br>
<br>



## Appendix

### Voltage Shifting

The tools you use to interface with debug ports or memory chips will need to
"speak" at a compatible voltage of the target. If you are using tools that
already have built-in voltage regulation support for I/O (such as the
JTAGulator) this may not be of a concern. If you are using an Arduino,
RaspberryPi, AVR, etc, you will need to take care. Check first the voltages
across the target pins, memory or target components you intend to interface
with. Get an idea of their likely minimum and maximum voltages. 

For 3.3v and 5v targets, you can use either Arduino or RaspberryPi without
modification. Some Arduino boards are switchable between 3.3v and 5v. For 1.8,
1.6 or voltages higher then 5 I'd suggest these options in order of complexity:

-   Build a specialized voltage regulation shield. The 
    [inputProtectionShield](https://github.com/dxa4481/inputProtectionShield) 
    made by Dylan Ayrey was built and tested with JTAGenum. An additional fork
    if Dylan's shield has been built and tested by dipusone 
    [inputShieldProtection](https://github.com/dipusone/inputShieldProtection)
-   Cheap 4 or 8 pin bidirectional shift boards, as shown in image below. These
    can be found at [Sparkfun US/EU](https://www.sparkfun.com/products/12009),
    [Pimoroni UK/EU](https://shop.pimoroni.de/), [Adafruit
    US](http://www.adafruit.com/product/395), and others. For this arrangement,
    you provide a reference voltage to the LOW side of the shifter which matches
    your targets requirements and use the VCC pin from your Arduino as the
    reference voltage for the HIGH side. For a reference voltage you can use a
    cheap lab power supply or any other device that supplies the same voltage
    with enough amp (500mAh should suffice.) Note: a Teensy++ and other boards
    that have been modified and stepped down from 5v to 3.3v will not be able to
    drive more than 8 pins. So you may need to run your board at its native
    voltage.
    [<img src="images/DSC06723.jpg" width=350>](images/DSC06723.jpg)

### JTAG Software and Cables

You can find cheap cables such as those from Amontec or can build your own. When
you are scanning to find JTAG you may not need these. But when you want to debug
the running software (OCD, on-chip-debugging) you will need one.

OpenOCD is open source software for interfacing with most JTAG cables and works
well with ARM targets and some MIPS targets as well as a few obscure
architectures. You can search in the /usr/local/share/openocd directory for
hints of support for your target.

We have also had success with the relatively cheap J-Link cables which is also
supported by OpenOCD but also comes with its own software that provides some
broader support for MIPS targets though it is not open source.

### Firmware Analysis

When you have a dump of memory or even a firmware image, some basic techniques
can help in analyzing before disassemble and code analysis.

### Entropy

Entropy is the randomness of data when comparing bytes with neighboring bytes.
Entropy analysis code slides a window of N bytes across the data determining how
different byte B is from byte B+1. This helps in determining if your target data
is compressed, encrypted or reveals encryption keys and other distinctions
within the data.

The python based [Binwalk](https://github.com/devttys0/binwalk) tool provides
entropy graphs. Alternatively, others use libdisorder to generate graphs. The
following shows several entropy graphs for different types a data created using
libdisorder and gnuplot. See
[entropy_examples](https://github.com/cyphunk/entropy_examples) for more
examples and code to generate these examples.

**Examples**

4MB JPEG

![](images/4mbjpg.entropy.png)

Random (''dd if=/dev/random of=random bs=1m count=4'')

![](images/random.entropy.png)

Random Ziped. Notice common zip meta data cause larger Y scale

![](images/random.zip.entropy.png)

Random 4MB JPEG encrypted with RC2

![](images/4mbpng.rc2.entropy.png)

Note that if you have a binary image or firmware image the compressed portions,
encrypted portions and plaintext will become clearer as Y scales change.

### Signatures

Compression formats or file systems typically have static values in their header
that may be noticeable in the data. Signature analysis software will search
through a huge list of signatures and print offsets in your target data.
[Binwalk](https://github.com/devttys0/binwalk) includes signature tools and
there are standalone tools such as [Signsrch via
wine](http://aluigi.altervista.org/mytoolz.htm) or [sigscan
osx/linux](http://cypherpoet.com/tmp/sigscan/). The output will resemble:

    0x00000000: ELF {
        machine: MIPS I
        class:   LSB
        bits:    32-bit
        type:    executable
    }
    0x00056b85: [type: data, len: 0004]  LZMA2
    0x002772b0: [type: data, len: 0004]  JFFS2
    0x00277598: [type: data, len: 0016]  SHA1
    0x00279da0: [type: code, len: 1024]  CRC32
    0x0027ac40: [type: code, len: 0120]  zlib
    0x0027accc: [type: code, len: 0116]  zlib
    0x002814fc: [type: code, len: 1024]  CRC32
    0x002e7944 GZIP compressed data {
        name:      "main.bin"
        method:    deflate
        type:      binary
        OS type:   Unix
    }

Or

    the file loaded in memory is very big so the scanning could take many time

    offset   num  description [bits.endian.size]
    --------------------------------------------
    002818fc 67   CRC-16-CCITT poly 0x1021 [16.le rev.512]
    00279da0 83   CRC-32-IEEE 802.3 poly 0x04C11DB7 [32.le rev.1024]
    002798a0 142  ACSS reverse sbox [..256]
    00277598 307  SHA1 / SHA0 / RIPEMD-160 initialization [32.le.20&]
    002716f7 309  padding used in hashing algorithms (0x80 0 ... 0) [..64]
    002798a0 1198 FFT and FHT routines rv_tbl [..128]
    00277cf0 1314 RawDES sbox1 [32.le.256]
    00277af0 1316 RawDES sbox2 [32.le.256]
    00277bf0 1318 RawDES sbox3 [32.le.256]
    002779f0 1320 RawDES sbox4 [32.le.256]
    002778f0 1322 RawDES sbox5 [32.le.256]
    002776f0 1324 RawDES sbox6 [32.le.256]
    002777f0 1326 RawDES sbox7 [32.le.256]
    002775f0 1328 RawDES sbox8 [32.le.256]
    00277598 1406 SHA1_DS [32.le.24]
    0027accc 1525 zinflate_lengthExtraBits [32.le.116]
    0027ac40 1529 zinflate_distanceExtraBits [32.le.120]
    0027ac3d 1530 zinflate_distanceExtraBits [32.be.120]
    00277598 1626 Lucifer (outerbridge) DFLTKY [..16]
    0027216c 2257 unlzx table_three [16.le.32]

You can use the byte offsets and slice the file (dd is your friend) and attempt
to decompress or mount file systems. For example to attempt to uncompress the
GZIP segment that _may_ have been found at ``0x002e7944``:   ``dd
if=targetfile.raw of=targetfile.002e7944.gz bs=1 skip=$((0x002e7944))``

### Serial Inverted

For some targets the serial interface may be inverted. To connect to these interfaces you can use a software serial interface or if your using a FTDI USB2Serial connector you can reconfigure the FTDI chip to invert RX and TX. 

* To Change FTDI USB2Serial configuration. Set RX and TX lines to inverted with the [FT PROG windows utility](https://ftdichip.com/utilities/) or on linux use [ftx-prog](https://github.com/richardeoin/ftx-prog) or [ftdi_prog](https://github.com/AlamyLiu/ftdi_prog). (alternatively the ``ftdi_eeprom`` utility that comes with libftdi: ``sudo ftdi_eeprom --read-eeprom /usr/share/doc/libftdipp1/example.conf``. That will write eeprom to ``eeprom.new`` (``filename`` value in the conf file) but this is a binary file you must then modify and write back) 

### JTAG OCD test configuration

After connecting JTAG emulator to correct pins, steps to check if it is active or disabled

* Segger JLink with SWD target:
  - ``JLinkExe -device Cortex-M0 -if SWD -Speed 4000``
  - ``JLinkExe -device Cortex-M0 -if JTAG -Speed 4000 -AutoConnect 1 -JTAGConf -1,-1``  
    (for supported ``-device`` types see [device list](https://www.segger.com/products/debug-probes/j-link/technology/cpus-and-devices/overview-of-supported-cpus-and-devices/) and use the same core name as listed, and see [user reference](https://wiki.segger.com/J-Link_Commander))
  - ``connect``  
    expected result: __Found SW-DP with ID 0xCHIPID__
  - ``halt``  
    expected result:  
    ```PC = 00011434, CycleCnt = 00000000
    R0 = 20000093, R1 = 0000008F, R2 = E000E200, R3 = 0000008F
    R4 = 20002058, R5 = 00000000, R6 = 00026084, R7 = 00000001
    R8 = FFFFFFFF, R9 = FFFFFFFF, R10= FFFFFFFF, R11= FFFFFFFF
    R12= 00000000
    SP(R13)= 20003BF0, MSP= 20003BF0, PSP= FFFFFFFC, R14(LR) = 0000114F
    XPSR = 61000000: APSR = nZCvq, EPSR = 01000000, IPSR = 000 (NoException)
    CFBP = 00000000, CONTROL = 00, FAULTMASK = 00, BASEPRI = 00, PRIMASK = 00
    FPU regs: FPU not enabled / not implemented on connected CPU.```
  - ``step``, ``go``, ``r``
  - ``savebin dump_0.bin 0x0, 0x1000000``
* OpenOCD
  - ```cat <<EOF > openocd.cfg
    interface jlink
    #adapter_khz 40
    adapter_khz 4000
    transport select swd
    proc attach () {
     init
     reset run
    }
    swd newdap ourtarget cpu -expected-id 0x{CHIPID}
    # -irlen 4
    dap create ourtarget.dap -chain-position ourtarget.cpu
    target create ourtarget.cpu cortex_m -dap ourtarget.dap
    #cortex_m dbginit```

## Vendor JTAG Specifications

While the general specifications of electrical characteristics and basic JTAG
functionality is standard between vendors there can be some variations. Here is
an archive of some vendor documentation concerning JTAG.

-   ARM ([full spec pdf](documents/ARM_JTAG_Interface_signals_JTAG_Electrical_Page29.pdf),  [electrical only](documents/ARM_JTAG_Interface_signals_JTAG_Electrical_Page29.png))
-   Freescale MC56F827xx ([full spec pdf](documents/Freescale_MC56F827xx_JTAG_Eletrical_Page4.pdf),  [electrical only](documents/Freescale_MC56F827xx_JTAG_Eletrical_Page4.png))
-   Example: Cypress FX3 [datasheet](https://www.cypress.com/file/140296/download) declares: _"The JTAG TDI, TMS, and TRST# signals have fixed 50k internal pull-ups, and the TCK signal has a fixed 10k pull-down resistor"_
