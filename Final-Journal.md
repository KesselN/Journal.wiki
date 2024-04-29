**Data Representation and Conversion**

Data representation is the basic format of how data is shown (or represented) within computers, and how to convert them from and to different formats (hexadecimal / binary / base-10)

Number System - the number system is divided into three distinctions for data representation: hexadecimal, binary, and base-10. These are used as the language to write and store data, and are interchangeable through multiple methods.


Characters - Letters or symbols used by different languages, these are designated multi-digit numbers to represent said number in as a single digit.


Unicode - A “language” which encapsulates almost all characters from various languages. Created in 1991, this language combines over tens of thousands of characters from different languages to create a semi-universal unit of code. It also has a 32-bit format, which is a massive upgrade from ASCII’s 7-bit.
ASCII - An early “language” that predates Unicode (1963). ASCII (American Standard Code for Information Interchange) is a smaller and less complex version of Unicode, but only supports English and only has a 7-bit format.


Unicode is still used to this day in data representation and has increased significantly to include emoticons and other new “characters” that have appeared in the past years.

-----

**Processors**

A Processor is the main control point of a computer, and stores/moves data around to manage the computer as it is being used.




CPU - The CPU (Central Processing Unit) is the main processor. It controls all data and stores/uses memory in various ways to assist the computer.


Computer Clock / Hertz - A computer clock is a set electrical signal measured by hertz that causes the CPU to perform different operations. Hertz is the measurement discovered by Heinrich Hertz, a German physicist that determines how many ticks the clock will cycle through in one second. 


Memory - Data that is stored in caches on the computer is called memory, and is used to perform different tasks on a computer at a time.




The CPU is being used as you read this, or as I type this, and as time passes even better processors are being developed and engineered.

-----

**Processes**

Processes are the main component in running a program, and all programs run via processes. These take up space within the processor and use memory space to keep the operation running.




PCB - The PCB (Process Control Block) is a table run by the OS to keep all processes managed, with each currently running process entered in a specific format complete with its process ID, state of the program, management info and more.


Process Managment - A way of determining where a process is at in management. It is divided into 5 areas:
Executing - this process is currently using the CPU, and the OS marks it as executing.
Waiting - this process is not currently using the CPU but is primed and awaiting CPU access.
Blocked - this process is unable to do anything and is awaiting on I/O, and the os marks it as blocked.
Suspended - this process can run, but its not currently being used so the OS marks it as suspended.
Ready - this process can run, but has not been primed for CPU access and is marked as Ready.


Process Scheduling - This is used to determine which processes run in a set order. The OS follows a ruleset that it adheres to in order to waste less time, but takes more CPU usage in the process.




Almost all processes are marked as ready while the OS is running, and some are waiting or executing even if we don’t see them on our screens directly.

-----

**Secondary Storage**

Secondary storage is an external storage device used to house data that the CPU can’t hold. 


Hard Drive Interfaces - Hard drive interfaces are divided into four types: IDE which has practically ceased to exist because of its age, SATA which is the most popular type of storage today, M2 is a new interface, and SCSI which is a server based hard drive interface.


Disk (and its terminologies) - The disk is where all the data is stored, and is composed of:
Platters - a single disk within the drive itself which is composed of
Tracks - rings that make up the platters which hold
Sectors - divided portions of a track which store data/memory.
Cylinder - a recurring or duplicate set of tracks that repeat on every platter
Surface - the top and bottom face of a platter.


RAID - Raid is a form of storage which has a significant advantage over SSDs and HDDs, which is its form of data recoverability in the case of sudden failure. It can come in multiple different versions, each with its own levels of fault tolerance (some actually don’t have a fault tolerance, which can result in losing data even when using RAID!).




Raid has multiple different versions, which include: RAID 0 (no fault tolerance), RAID 1 (some fault tolerance but slower in comparison), RAID 10 / 1+0 (secure fault tolerance but drastically slower in comparison), RAID 5 (strange because it uses a parity system which is often extraordinary slow and is not as reliable, while also having a slow data recovering time, and on top of that requires at least 3 drives).


-----

**System Integration**

System integration is constructing a computer with parts that match eachothers limitations or needs. 




Chipset - A requirement for a CPU to fit in a specific motherboard. If the motherboard doesn’t have a chipset which is compatible with the CPU, it will be rendered incompatible. The RAM also must be compatible with the chipset, making this extremely important.


GPU - the Graphics Processor Unit, which handles all of the video aspects of computers. This is bulky (usually comes with pre installed fans) and requires a ton of power to run.


Power Supply - Probably the most important part, because it is needed to accurately and continuously feed strenous amounts of power to each part while running, and has to comply with each parts specific demand.




The CPU is potentially the hardest part to fit comfortably in a computer case because of the potential of needing a massive computer fan to cool it, which could take space from other necessities such as the power, gpu or ram.

-----

**System Administration Tools**

System utilities / administration tools are used to accurately tell us what the computer is doing, and can be used to find errors and assist the computer in multiple ways (human intervention).


Viewing Programs - Task Manager, Activity Monitor, System Monitor, and top are the built-in systems to view each and every running (or suspended) application on the computer.


Command Line Tools - single lined commands which allow for automation or assistance in handling tasks and can be combined with other tools and scripts.


Backup Program - A program which allows you to load older versions of the OS if something goes wrong that effects your current OS. System Restore and Time Machine are two built-in OS tools that can be used to do this.




Task manager is used not just to end applications, but also can be used to monitor almost everything each task does on the computer, from the amount of CPU the process uses to which application opens on computer start-up to even seeing how much memory, cpu, and disk each user is taking at the time.

-----

**Input / Output**

Input devices are used to send or transmit data and instructions to the computer for processes, while output devices lets the computer show or transmit the end result of a process.




Serial / Parallel Data Transmission - Serial data transmission sends bits over a longer distance over time, which results in a slower but cleaner and effective way to transmit data. Parallel data transmission sends all bytes simultaneously over in a shorter distance, allowing for faster but less effective way to transmit data.


Polling - The system continuously waits for a specific bit within the register and when an I/O device receives data it will flip that bit, causing the system to process the data before going back to waiting. The system is “polling” while it is waiting for the specific bit to flip.


System Interrupts - When an I/O receives data and flips the bit, it will send a signal to the system which is not instantaneous, as the system might be handling other things at that time. If multiple interrupts happen at the same time, they are handled based on priority. 




Despite Serial and Parallel data transmission using different wire types (usb vs hdm), they can be connected using certain methods such as cables (usb to hdm) or adapters.

-----

**Networking**

Networks connect computers to other pieces of equipment, such as printers, external devices, or other computers from varying distances depending on what type of network is being used.


WAN, MAN, LAN, PAN Networks - Each of these are networks that connect to different ranges, with WAN being the farthest (proposed) range network, while PAN is the shortest. They are mostly determined by what tech each uses (such as PAN using bluetooth) and the networks size.


Topology (in computers) - This is a way of showing how devices are strung together to connect with eachother. The four main topologies are:
Bus - a single cable runs through a line of devices and connects them all, making it relatively cheap but runs the high risk of losing everything if the cable is disrupted. A single cable also means only one device can transmit at a time.
Ring - a “token” is created and passed around in an order (like a circle) to each device, which allows said device with the ring to use the network. This is easy and every system has an equal chance to use the network, but is inefficient due to many devices being unused.
Mesh - A system that strings all devices in with multiple cables, allowing for a high fault tolerance design, so if one string fails the rest stay operational. However, using so many cables is extremely cost heavy, and would not do well in a large operation.
Star - A main hub is used that feeds cables to each device individually, meaning the fault tolerance is extremely high just like mesh, however if the main hub fails then the entire operation would go down with it. 


IP Address - The IP (internet protocol) address is a string of numbers which identifies your computer when it communicates over a network. 


The IP Address is possible to hide via a VPN or Virtual Private Network. (I dont really have a good one for this)

-----

**Scripting**

Scripting is used to create… well scripts that allow the user or computer to do or access things in a fast and easy manner.


CMD - CMD is an application (command prompt) which allows for the creation of scripts or running command lines.


Powershell - A command line interface that comes with Windows. Lets you interact with your computer.


cmdlets -  commands in powershell are called cmdlets.


Using cmds has a chance to doing irreversible damage such as instantly deleting an important file or directory without warning.

-----

**Linux**

Linux is the best operating system for developers because of its easy to work with changeability and is free, with the ability to work on almost any operating system.


MULTICS - MULTICS (Multiplexed Information and Computing Services) was an OS designed and owned by Bell Labs. It then broke up and became Unix.


UNIX - One step from Linux, UNICS (Uniplex Information and Computing Services) was created by five people under Bell Labs, before being renamed to UNIX because the name was too hard to remember. It was published as an open source OS that required hardware to use (published open source before renaming).


Linux - Linux is the main operating system that is derived from UNIX. It is an open source operating system and runs alongside GNU and is currently used all around the world. Created by Linus Torvalds, in 1991 he made Linux open source (free software movement begins).


Despite not having any built in security systems, due to Linux’s way of arranging users and permissions, it is extremely easy to secure and allows for a ton of interchangeability within. 

-----

**Security**

Security is important for computers and all devices, as storing vital information on devices leads to unwanted people wanting to take that information for themselves. Thus security is needed to prevent these people from taking your, or others, information.


Vulnerability - A vulnerability is a “weak spot” or weakness in a device, process, or website that can be abused to give access to unwanted guests.


Authentication and Authorization - Authentication allows computers to confirm if the person who is accessing important information is authorized to, and authorization provides another layer of security by double checking its the correct person in case authentication was breached.


Network Security - Firewalls allow for strong security against unauthorized programs and unwanted network traffic from entering your computer or network.


Using any sort of firewall is better than not using one at all, and keeping physical copies of important information and passwords are extremely useful as a hacker (hopefully) will not be able to access important information if your password isn’t on your computer desktop or on a website somewhere.

-----

**Digital forensics**

Digital forensics is the study and research in finding crucial evidence and information in the court of law by using scientific methods and expertise in the field.


Recovery, investigation, and examination - The idea of finding or recovering data from a device, investigating that information and examining it in the court of law.


Evidence - the product of digital forensics, which often resolves civil disputes, internal investigations, criminal investigations and so fourth. 


Forensic Process - Like recovery, investigation, and examination, the idea behind the forensic process is almost the same. It involves Collect, Examine, Analyze, and Report. Collecting data, examining evidence, analyzing to determine if it will hold up or bring substance to the court of law, and reporting it in documents and providing statements.


Digital Forensics can be used not just for computers, but for phones, data networks, servers, wifi, cameras and anything that can connect to any network. 

