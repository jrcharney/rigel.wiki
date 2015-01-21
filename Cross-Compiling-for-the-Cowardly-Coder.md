__Cross Compiling__ is the process of using one machine with one type of computer architecture to compile code for another machine that uses a different kind of computer architecture.

## But first a little bit of computer science

Using the phrase __computer archtecture__ is a misnomer actually as computer architecture is generally defined as the _set of disciplines_ that describes a computer system by specifying its parts and their relations.  What we really refer to is a specific topic of computer architecture which is (in a sense) tangeble: the __instruction set architecture__, or __ISA__, or simply __instruction set__.

But first, let's start from the very beginning...the _very_ beginning.

Before we had all these complex systems, we just had __electricity__, the set of physical phenomena associated with the presence and flow of electric charge.  We've know about it for millenia, but we could never understand how to use it until the late 19th century and throughout the 20th century we learned how to manipulate electricity.

We learned how to create electronic components which when put together created an electrical circuit.  One circuit became a network of circuits.  Over time we realized how to make these analog components into digital components by elevating the energy levels like locks in canal.  Those parts became even smaller when we realized certain materials had conductive properties that when put together could create a device called a semiconductor.  These semiconductors became part of integrated circuits (ICs) that could be used to execute instructions just by modifying the level of potential difference known as voltage.  From there a whole bunch of ICs were put together to make a device called a microprocessors.  Various microprocessors were designed to handle certain tasks like arthimetic and logic (ALUs), digital signal processing, whatever.  When a whole bunch of microprocessors with various task were put together in a single microprocessor they form the __Central Processing Unit__ (__CPU__).

Chances are throughout your life you have used hundreds, if not thousands, of these devices from just using a TV remote, to using a calculator, to using the computer you are currently reading this article on, or maybe even the printer that prints out this page.  That used a CPU and ICs and electronic components.

But _how_ they are put together can often determine how functional our machines are.

The two major instruction sets are __Complex Instruction Set Computing__ (__CISC__) and __Reduced Instruction Set Computing__ (__RISC__).  Throughout your life you have no doubt used plenty of electronics that has a CPU that uses one of these two instruction sets.

CISC can generally be found in desktop, laptops, gaming consoles, anything that needs to compute complex computing instruction quickly.

RISC can generally be found in cellphones, tablets, [Single-board computers](Single-board computer), and various small electronic devices where a computer is needed.  Oddly enough, most electronics will use this set.  If you need something that just needs to do at least one task, RISC will be there.  Thus you'll likely find RISC in TVs, DVD players, Streaming media devices, computer routers, computer modems, automotive dashboards, etc.

One particular kind of RISC architecture that is often used is called _ARM_ which originally stood for "Acorn RISC Machine" where Acorn Computers was the company that developed it in 1983 before changing their name to Advanced RISC Machines Ltd in 1990 and the acronym to "Advanced RISC Machines" after a joint venture between Acorn, Apple Computer (now just Apple, Inc.) and VLSI Technology.  The ARM company it self was a victim of the Dot-Com Bubble and in 2000, thanks to some shareholder meddling at  Morgan Stanley Dean Witter Group, Acorn which was renamed Elemenet 14, was picked up by Broadcom.

The ARM name continues to exist as a holding company ARM Holdings plc.  Broadcom having access to ARM technology used the ARM architecture to develop the [Raspberry Pi](Raspberry Pi).  However Broadcom has been accused many times by the Free Software Foundation of not being open to open source development even though the Raspberry Pi is a Linux computer.  There is evidence to back this up as Hardkernel Co., Ltd, a company based out of South Korea than makes another ARM based SBC called [Odroid](Odroid) was asked not to create their own version of the Raspberry Pi called the Odroid-W which used a Broadcom BCM2835 ARM11 CPU.

Personally, I see this as no loss to the Odroid people even though they were looking to make a more affordable version of their Odroid SBCs, most of which outperform the Raspberry Pi.  But if one company wants to sell an SBC for $35 and another wants to sell theirs for $65 with 16 times more power that that $35 SBC, does that $35 SBC still look interesting or does paying $65 for something better pique your interest?

OK, enough science and history.  Time for some programming!

## Cross Compiling

The general set up is we are going to need to use a machine with a CISC instruction set (which generally will have an i386 or x86_64 architecture) to create an __image file__ generally ending with `.iso`.  Basically this is creating an image that often would be mounted on optical media, but can also be mounted on a thumb drive or SD card. 

## See also
* [Linux From Scratch](Linux From Scratch)
* [Linux From Scratch in an Hour](Linux From Scratch in an Hour)

## External Links
* [Cross-compiling Linux From Scratch](http://trac.clfs.org/)
* [Step-by-step Cross-compling a Kernel](http://odroid.us/mediawiki/index.php?title=Step-by-step_Cross-compiling_a_Kernel) - Odroid Wiki (mostly debian)
* [Automated Linux From Scratch](http://linuxfromscratch.org/alfs/)
