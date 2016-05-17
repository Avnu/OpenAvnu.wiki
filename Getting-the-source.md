== Getting the source==
*Use the following command to install the required packages
**sudo apt-get install libgstreamer0.10-dev libgstreamer-plugins-base0.10-dev cmake libpcap-dev libreadline-dev libpci-dev libsndfile-dev libjack-jackd2-dev
**There might be a few more that I missed because it was already installed.

*Get the sources
**git clone https://github.com/AVnu/Open-AVB.git
**cd Open-AVB
**Edit .gitmodules
***Old: url = git@github.com:cpputest/cpputest.git
***New: url = ../../cpputest/cpputest.git
**git submodule init; git submodule sync; git submodule update
**cd avdecc-lib
**git submodule init; git submodule update

=== Building ===
*From the Open-AVB directory do:
*cd avdecc-lib/jdksavdecc-c/
*cmake .
*make
*cd ..
*cmake .
*make
*cd ..
*./travis.sh

*cmake is only required to generate the Makefiles during the first build.