You really need to first read the original Diolan documentation, that explains 99% of everything.

For some reason the documentation is difficult to find from their website or with google, here is the link to it:

[http://usb-pic.org/usb-pic-bootloader](http://usb-pic.org/usb-pic-bootloader)

This project ('diolan-plu2') contains just the bootloader firmware source code, which you'll need to compile and 'flash' to your device.  The (load)[https://github.com/nyholku/diolan-plus2/blob/master/src/load] script shows how to do that with the PICKit2.

You also need to get the `encoder` and `fw_update` from Diolan, you can download them from this page:

[https://diolan.com/pic-bootloader](https://diolan.com/pic-bootloader)

I've read that the `fw_update` maybe difficult to get to compile in Linux or Mac OS and that it is too complicated piece of code.

The Dangerous Prototype project seems to have a `fw_update` of their own, maybe try that if you run out of luck with the Diolan's. You can find it from the following link:

[Dangerous Prototypes' fw_update](http://code.google.com/p/dangerous-prototypes-open-hardware/source/browse/#svn%2Ftrunk%2FBootloaders%2FUSB-HID-Diolan%2F18F2550%2Ffw_update)

I don't know, I haven't tried it as I have my own Java based firmware updater. 
