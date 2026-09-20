# Nanotrasen technology is old.

This primer is meant to help the reader understand the primary differences between the station's various computers, with a bit of Real Life background on their inspirations. Refer to the wiki's pages on each topic to learn how to use the computers themselves.

## Glossary

- operating system (OS): A program running in the background of a computer that provides services and abstractions for the programs running on top of it, and ultimately for the user using it.
- storage medium: Hard disk drives, floppy disk drives, magnetic tape drives, optical disc drives, solid state drives, flash memory cards. Anywhere data can be kept that will persist when the computer is turned off.
- file system: Storage media can have a system for naming and accessing individual files and organizing them into a heirarchy of directories (also known as folders). Without a file system, storage areas are treated as blobs of data and the user must know where the data they want begins and ends.
- shell (command line): Provides basic OS programs to perform everyday operations like reading, renaming, copying, deleting, printing, etc. files and otherwise servicing the storage media they are on. Also used to perform OS operations like connecting to a network, and to run other programs that aren't included in the OS.
- microcomputer: Computing as we know it now. Everything from smartphones to game consoles to large data centers and modern supercomputer "mainframes" run microcomputing hardware tracing lineage back to the 1980s.

## The Mainframe: DWAINE

A mainframe is the general term for a large, powerful, centralized computer that runs programs on behalf of users, including batch processing datasets. It's the type of computer that was relyed upon for multitasking, and for accessing big expensive peripheral devices like storage media (primarily tape drives) and line printers, before the microcomputer became inexpensive and powerful enough. It is also notably a category dominated almost entirely by IBM during its time on top.

At first they were programmed manually or with giant stacks of punch cards, and could only run one program at a time. They gained operating systems in the 1970s such as IBM's MVS, featuring timesharing that allowed multiple programs and users to run at once. While Unix wasn't created for mainframes—it was developed for the "minicomputer", a category between mainframes and microcomputers—its popularity did lead some companies to port Unix to IBM mainframes.

DWAINE is the operating system running on the station's mainframe. It's a stripped-back version of Unix; if one has used Linux then one knows the shape of both the file system and the shell, though it lacks plenty of modern conveniences. The mainframe, true to its namesake, is not accessed directly. It must be connected to over the network (a.k.a. powernet, PNET) typically using a terminal. Multiple users can be connected to the mainframe and it runs all of the programs and peripheral devices for them.

DWAINE has a typical Unix file system heirarchy, with a single root `/` and familiar directory names like `/mnt`, `/home`, `/bin`, etc. Peripherals connected to the mainframe are accessed through `/mnt` (mount), `/home` is for users' personal files and folders, `/bin` (binary) is where programs live. There is also a special mount point that refers to the terminal the user is using: Copying a file to `/mnt/term` will transmit it to the terminal for storing locally.

## The Terminal: TermOS

Terminals (known as dumb terminals when they're especially featureless) were originally typewriters with modems stuck to them, known as teletypes or teleprinters. Using encodings developed earlier for telegraphy, these very simple devices translated typewriter button presses into signals to run commands on a mainframe, and for commands from the mainframe to be converted into typing and paper feeding motions on the typewriter. Eventually, the popularity of television made CRT video terminals cheap enough to become the standard.

However, even video terminals don't have much going on by themselves. The firmware they run is still just enough to access the mainframe, send keypresses, and put stuff on the screen. This means all computing is done and all data is stored on the mainframe, with the terminal being an austere human interface device.

Station terminals run TermOS, which is thankfully somewhat more capable than a dumb terminal. TermOS is powernet-aware, meaning it can connect to any networked device, and can even ping the network for all the addresses of devices that will reply to it, including the mainframe. It's also file-aware, and has three commands for loading, storing, and transmitting a file to and from a disk drive installed in the terminal. But aside from that, it must connect to the mainframe to use DWAINE.

## The Console: ThinkDOS

Station consoles (computers in security, medbay, customs, the bridge, etc.), Personal Computers, and the foldable computers (laptops) run ThinkDOS. DOS is short for Disk Operating System, a family of OSes from the early 1980s to early 1990s that were developed for microcomputers, using a text-oriented design and capable of running programs and accessing files without a connection to a mainframe. Windows is the descendant of MS-DOS.

Some earlier microcomputers such as the "home computers" had no real OS; they had a BASIC interpreter and expected users to write their own programs and perform hardware operations directly, though they could of course run programs written by others. DOS provided the basic package of an OS: A shell and pre-installed programs, a file system for storing and accessing files by name and directory, and storage media abstractions known as "drive letters" (typically, the first floppy drive was assigned to `A:`, and the first hard drive was assigned `C:`). Rather than a single root directory like Unix, each drive letter serves as the root of that storage device.

Compared with other OSes of the day like Macintosh, Amiga, and Unix, DOS tended to be barebones. All programs running on DOS accessed the hardware directly, there was no concept of a "user" or "permissions" so no logging in or out and no read or write protection for files, and there was no multitasking (the program you are running is the only program running other than DOS itself).

ThinkDOS is slightly more advanced, but not by much. It has a login process using an ID card, but this only provides access and logging, not a personal user directory or read/write protections: Everything on the computer is accessible by everyone with access, even after logging out. It doesn't use drive letters, but does use easy mnemonics: `hd0` for the hard drive, `fd0` for the floppy drive, and (rarely) `sd0` for a second floppy drive. Unlike a terminal, it can perform all of its basic operations without a network connection, including copying files and programs between drives and running programs locally. The big difference is that some programs like SigCatcher and Ping can run in the background.

A ThinkDOS computer can be used to access the mainframe and run DWAINE commands through a terminal emulator program called FROG. It's on the Network Tools floppy disk, often found in Technical Storage and available to purchase from SoftTech vendors.