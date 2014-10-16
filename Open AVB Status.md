
This page contains status information for various AVB modules

## igb

An Intel NIC driver for linux that supports AVB requirements.

Code is stable and production ready.

## MRP

## gPTP

## MAAP

## simple talker

## simple listener

## jack

## gstreamer

## AVDECC Endpoint

## AVTP

* need a library for packing and unpack stream packets

## KNOWN ISSUES
* igb (lib) - The API to configure the Qav class shaper on HW needs to be re-worked. Plans are to change from the current percentage of bandwidth to instead have the application supply the TSpec parameters (the interval as well as expected packet size) to compute internally the media rate.
* igb (lib) The HiCredit calculation is broken. The value itself only matters functionally when something else is broken - e.g. the LAN driver does an TCP segmentation offload (64KB+ TCP send) on the best effort queue, sends a jumbo frame, or enables network proxy modes in firmware while the system is streaming AVB content. 
* simple_talker.c - The example application relies on the timed transmission rather than the class shaper.

## FUTURE PLANS
* Improve the local control interface to the MRP daemon to client applications. The text-based interface via UDP is clumsy, and artificially limited to 1500 bytes (which doesn't work with large numbers of streams to manage).
* Include 1722 library code to handle the various media encapsulation formats.
* Include various 1722.1 daemons to manage multicast address allocation, device control.
* Extend simple_talker.c to stream fully compliant 1722 SAF audio.

