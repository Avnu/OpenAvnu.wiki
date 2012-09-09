maintainer: eric.mann AT intel.com

Intel created the Open AVB repository to encourage collaborative source code development for AVB technology enabling. By publishing the source code, our intent is to encourage standardization, stability and inter-operability between multiple vendors. This repository - created by the Intel LAN Access Division - contains primarily network building block components - drivers, libraries, example applications and daemon source code - that are required to build an AVB system. It is planned to eventually include the various packet encapsulation types, protocol discovery daemons, common libraries to convert media clocks to AVB clocks (and vice versa), and drivers. 

This repository does not include all components required to build a full production AVB system (e.g. a turnkey solution to stream stored or live audio or video content). Some simple example applications will be provided which illustrate the flow - but a professional AVB system requires a full media stack - including audio and video inputs and outputs, media processing elements, and various graphical user interfaces. Various companies provide such integrated solutions. 

## LICENSING AND CONTRIBUTION GUIDELINES

To the extent possible, content is licensed under BSD licensing terms. Linux kernel mode components are provided under a GPLv2 license. The specific license information is included in the various directories to eliminate confusion. We encourage you to review the ‘LICENSE’ file included in the head of the various subdirectories for details.

Third party submissions are welcomed. Our intent for third party content contributions is to enable derivative products with minimal licensing entanglements. Practically speaking, this means we would enforce (a) an original-source attestation for any contributed content, and (b) rejecting patches with GPL content into existing “BSD” licensed components. Third party copyrights can be included provided they do not narrow the licensing terms of an existing component. 

Prior to accepting a commit, Intel will perform scans using third-party tools to identify suspected hits of GPL code. Intel will also perform vulnerability scans of patches in an attempt to find various coding errors such as memory leaks, buffer overflows and usage of uninitialized variables. The submitter will be asked to correct any detected issues prior to a commit.

## CURRENT FEATURES
The repository includes 
* a modified Intel igb driver - igb_avb
* a user-mode library which connects to the igb_avb driver and enables various AVB features from user-space
* an MRP daemon (required to detect AVB domains, and establish stream connections via SRP)
* simple example applications - currently illustrating how to use the igb_avb driver in conjunction with the MRP daemon.

## KNOWN ISSUES
* igb (lib) - The API to configure the Qav class shaper on HW needs to be re-worked. Plans are to change from the current percentage of bandwidth to instead have the application supply the TSpec parameters (the interval as well as expected packet size) to compute internally the media rate.
* igb (lib) The HiCredit calculation is broken. The value itself only matters functionally when something else is broken - e.g. the LAN driver does an TCP segmentation offload (64KB+ TCP send) on the best effort queue, sends a jumbo frame, or enables network proxy modes in firmware while the system is streaming AVB content. 
* simple_talker.c - The example application relies on the timed transmission rather than the class shaper.

## FUTURE PLANS
* Fix known issues.
* Supply an AVB-specific gptp daemon - functional on Linux 3.4 and later kernels, as well as Windows (with special NDIS drivers TBA).
* Refactor the MRP daemon code to make it more readable (split out the mmrp, mvrp and msrp code into separate modules). Eliminate some of the redundancy.
* Improve the local control interface to the MRP daemon to client applications. The text-based interface via UDP is clumsy, and artificially limited to 1500 bytes (which doesn't work with large numbers of streams to manage).
* Port the MRP daemon to Windows.
* Include 1722 library code to handle the various media encapsulation formats.
* Include various 1722.1 daemons to manage multicast address allocation, device control.
* Extend simple_talker.c to stream fully compliant 1722 SAF audio.

