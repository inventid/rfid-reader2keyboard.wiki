Of course getting stuff to work on Linux is always a bit of a hassle, especially concerning hardware.
The following list should get you up to speed in no-time at all, in order to get a standard ACS ACR122U scanner hooked up to your PC with this small program.

1. Install Ubuntu 14.04
1. Update all the things `sudo apt-get update && sudo apt-get upgrade -y`
1. Install some NFC libraries `sudo apt-get install libccid pcscd libpcsclite-dev libpcsclite1`
1. Install Java8 `sudo add-apt-repository ppa:webupd8team/java && sudo apt-get update && sudo apt-get install oracle-java8-installer`
1. Install the drivers through http://www.acs.com.hk/en/products/3/acr122u-usb-nfc-reader/
1. Unload a kernel module `sudo modprobe -r pn533` (or add it to the kernel blacklist)
1. Start the service `sudo service pcscd restart`
1. Download the `.jar` file in the releases tab
1. since Linux is so standardized, locate your copy of `libpcsclite.so.1` since its not where Java expects it is `locate libpcsclite.so.1`
1. Run the jar `java -Dsun.security.smartcardio.library=<Found location in the previous step> -jar rfid-reader2keyboard.jar`