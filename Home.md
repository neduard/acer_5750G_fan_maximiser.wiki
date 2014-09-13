# Disclaimer
1. Information contained in this page is purely for educational purposes. I can only say this solution worked for me and only for me. It might work for you as well, it might not. If it works, more than likely it will decrease the lifespan of your laptop's fan. **I will not take any responsibility for anything that happens after using software referenced on this page. Use at your own risk!**
2. This document is a detailed description of something that might or might not interest you. If you haven't yet, I would suggest you first visit **INSERT LINK HERE** to see if this document might interest you or not.
3. Feel free to contact me with any queries / comments about this page.

# Abstract
The Acer 5750G laptop can sometimes overheat during periods of intense CPU/GPU usage. Normally, the hardware automatically adjusts the fan speed to compensate. However, even when the sensors report temperatures of about 80^^o^^C, the fan is only spinning at about 70% of its maximum RPM. Allegedly, this is intentional: Acer designed the hardware such that the fan spins at maximum RPM only when the temperature reaches 100 C [((bibcite 1))]; indeed, this seems to be indicated in the service manual [((bibcite 2))].
Users have complained about their laptops (at least 5750G and 5755G suffer from this problem) getting hot and how the fan can go faster and it does spin at 100% power when performing a BIOS update [((bibcite 4))]. Acer then released a solution in the form of a simple .exe that forces the fan to maximum RPM [((bibcite 3))].
No equivalent application was released for GNU/Linux. As such, the assembly code of the FanController.exe utility was analysed (reverse engineered) and a port was created.

# Motivation
## Why did I decide to write this document?
* provide a set of references and information to anybody using GNU/Linux and interested in resolving overheating issue with their Acer 5750 (or similar) laptop
* give a complete description of what was done, to hopefully ease future cases of EC firmware reverse engineering
* provide an account for education purposes of how simple reverse engineering can be accomplished
## Why did I go through all this trouble to have an equivalent application on GNU/Linux?
Normally, on my Acer 5750G with 3.12.13 Linux the CPU temperature is within limits. When I compile software for long periods of time (which happens quite often since I use a source-based distribution) the CPU temperature can rise without limit. Once, I left the laptop unattended and the temperature climbed to around 90C. I immediately stopped all CPU intensive applications and the temperature started dropping.

To prevent this from happening again, I generally reduce CPU power to 70%. However, this results in longer compilation times.

Overheating can also occur when playing graphic intensive games.

Acer's application proved that it was possible to force fan to spin at full speed.
I could've asked Acer for a port, but they seem to support only OEM version of Windows [((bibcite 5))].
Asking would've also implied waiting and it definitely wouldn't have been as fun. 

# Disassembling FanController.exe
The FanController utility was originally posted [http://community.acer.com/t5/Notebooks-Netbooks/Fan-Control-Problems-With-5750G-And-similar-machines/m-p/199637/highlight/true#M33756 here].
It consists of a simple executable (FanController.exe) with two buttons: one that sets fan speed to "Normal" and one that sets it to "Full Speed".

The reverse engineering was done almost entirely using [http://www.ollydbg.de/ OllyDbg].
Address randomization (ASLR) was disabled in order to ease remembering and working with offsets. Tutorials [http://thelegendofrandom.com/blog/archives/1990 here] and [http://digital-forensics.sans.org/blog/2014/02/17/malware-analysis-and-aslr-on-windows-8-1 here]. I followed the first tutorial: Use CFF Explorer to enable "Relocation info stripped from file" flag (Nt Headers->File Headers->Characteristics).

## dynamic loading of eblib.dll and importing EC_686CPort_ReceiveCOMM
The first step was to notice that FanController.exe dynamically imported eblib.dll and that it also got a reference to "EC_686CPort_ReceiveCOMM".
That function was called from two places at **TODO: insert address** and **TODO: insert address**. These seem like callback they are called respectively when the two buttons are pressed. From then it was just a matter of determining what information was passed to eblib.EC_686CPort_ReceiveCOMM and what it did with it.
It turns out the "magic" function takes just 4 arguments: an in buffer and an out buffer. When called from the "Normal speed" callback, the in buffer contained the value 0x76 and when called from the "Full speed" callback, the value was 0x77. Otherwise, both handler functions were identical and discarded all bytes from the out buffer (which was of size 0x14 and was always filled of 0xE0 values).

**todo:**
Error strings in eblib.dll (printf("%s: error", __func__)), they gave away information about the functions.

Starting from leaf functions working our way back.

It did standard WinAPI calls. CreateDevice, DeviceIoControl, give here magic value for CTL_CODE.

Mention magic value of wait function (10000 iterations).

Taking notes, putting it all together. Give steps:
The function that does the fun stuff is eblib.0x4A90.
Note1: all waits on bitmasks are from port 0x6C.
Note2: indentation here means "stuff happening inside subfunction"
eblib.0x4A90:
* wait until mask 0x80 is 0x0, if fail/timeout, exit
* do some sort of intro sequence:
  * read byte from 0x68
  * wait until mask 0x02 is 0x0 do not check result.
  * write 0x59 to 0x6C
* call function that "does the magic":
  * wait until mask 0x02 is 0x0
  * write CMD (76 or 77) to port 0x68
* call function to read rx bytes (there are however discarded by fancontroller):
  * wait until mask 0x01 is 0x01
  * read byte from port 0x68
  * repeat until all 0x14 rx bytes have been read.
* do some sort of outro sequence (similar to one where we write 0x59 to 0x6C)
  * read byte from 0x68
  * wait until mask 0x02 is 0x0 do not check result.
  * write 0xFF to 0x6C

## Write equivalent in Visual C
it was easy because we had essentially all WinAPI calls that were being performed to the LPCDriver

# Port to GNU/Linux and similar platforms
EC normally is 0x62 and 0x66, but notice here we used ports 0x68 and 0x6C.
Previous Acer fan controls on Linux (acer_acpi / acerhdf). Used acer_ec.pl as base. Notice some similarities.
But essentially switched the two sets of ports and stuff worked.

# Further work

[[bibliography]]
: 1 : http://forum.notebookreview.com/acer/729876-ec-firmware-mod-acer-laptop.html
: 2 : Acer Aspire 5750G Service Manual, Page 35, "CPU Fan True Value Table (Tj = 105)"
: 3 : http://community.acer.com/t5/Notebooks-Netbooks/Fan-Control-Problems-With-5750G-And-similar-machines/td-p/12555/page/19
: 4 : http://community.acer.com/t5/Notebooks-Netbooks/Fan-Control-Problems-With-5750G-And-similar-machines/td-p/12555
: 5 : http://community.acer.com/t5/Notebooks-Netbooks/Fan-Control-Problems-With-5750G-And-similar-machines/m-p/197779/highlight/true#M33477
[[/bibliography]]