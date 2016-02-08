OTA (Over-The Air) Updates allow the ESP8266 to update itself via the WiFi connection.

esp-open-rtos currently supports OTA updates via TFTP, using a built-in TFTP server.

**Important**: TFTP updating is not secure and is not suitable for distribution to end users or use over insecure networks where other parties may have access. Do not use this mechanism for production systems! [This issue](https://github.com/SuperHouse/esp-open-rtos/issues/20) explains the current challenges to having a production-safe OTA update mechanism using TLS.

# Using rboot Bootloader

OTA updates use the open source [rboot](http://github.com/raburton/rboot) bootloader by raburton. This bootloader is not used for the default non-OTA firmware images built by esp-open-rtos.

Note that esp-open-rtos is not a configuration officially supported by esp-open-rtos, so please report bugs to us not to raburton!

# "Big flash" mode

rboot supports having multiple "slots" (two slots by default) for firmware, where a valid image can be contained in any slot. A field in the rboot configuration sector (located near the beginning of the flash) tells it which slot to boot from. During an OTA, the update mechanism will write to an alternative slot (ie if firmware runs from slot 1 then it will write to slot 0), and then update the config sector to boot from this slot.

rboot support "big flash" and "non-big-flash" modes. esp-open-rtos only supports using rboot in "big flash" mode. In "big flash" mode every firmware image is flashed at the same offset, modulo 1 megabyte, in the flash. This is handy because the ESP8266 can only map up to 1 megabyte of flash into the execution space at a time, so we can compile one binary image and flash it to any slot. The bootloader switches the flash mapping so a constant address range will point to the current slot.

"Big flash" mode is not the default, so we need to enable it in rboot (see below).

# Steps to support OTA updates

## 1. Install esptool2

A different image tool is required for use with rboot. [Clone/download esptool2 from here](https://github.com/raburton/esptool2) and build it. You can either place it on your PATH or set the `IMGTOOL` environment variable in [a `local.mk` file](https://github.com/SuperHouse/esp-open-rtos/wiki/Build-Process#overriding-variables) to pass a full path to esptool2.

## 2. Download, update, then build rboot

Download [rboot from its git repo](https://github.com/raburton/rboot).

Edit the `rboot.h` header and enable BOOT_BIG_FLASH by uncommenting the `#define`:
```
// uncomment to enable big flash support (>1MB)
#define BOOT_BIG_FLASH
```

Use 'make' to build the rboot bootloader image. You may need to pass an ESPTOOL2= environment variable to make, so it can find the path to esptool2.

If esptool2 is on your path then this should work:

```
make ESPTOOL2=
```

## 3. Flash rboot to the ESP

You only need to do this once. Although if you flash a non-OTA-enabled image to the esp8266 at offset 0, you'll need to flash rboot again.

I recommend erasing the flash entirely before flashing rboot:

```
esptool.py -p /dev/ttyUSB0 erase_flash
esptool.py -p /dev/ttyUSB0 write_flash -fs 32m 0 firmware/rboot.bin
```

Replace the `-p` argument with the name of the serial port, and the `-fs` argument with the flash size (32Mbit is common on newer ESP-12/ESP-12E/ESP-12F modules).

## 4. Build and flash an OTA-enabled firmware

Any esp-open-rtos firmware can be OTA-enabled if you add `OTA=1` to the Makefile. Flashing a firmware built with `OTA=0` will flash over the top of rboot, and you'll have to flash the bootloader again.

If you're just getting started, try the ota_basic example in the esp-open-rtos source tree:

```
cd examples/ota_basic
make flash
```

... the output should indicate that the upload went to OTA slot 0 @ 0x2000:

```
$ make flash
Flashing OTA image slot 0 (bootloader not updated)
esptool.py -p /dev/ttyUSB0 --baud 460800 write_flash -fs 16m -fm qio -ff 40m 0x2000 ./firmware/ota_basic.bin
Connecting...
Erasing flash...
Took 1.21s to erase flash block
Wrote 225280 bytes at 0x00002000 in 6.9 seconds (261.5 kbit/s)...
```

... reset the ESP8266 and the ota_basic example should print a message indicating that it is currently running at slot 0/2, offset 0x2000.

## 6. OTA Updating over TFTP

The ota_basic example uses the built-in OTA TFTP server task to update. To flash a new image, look for the IP of the ESP8266 (printed on serial) then use the TFTP command line tool to upload the image:

```
tftp -v -m octet 192.168.0.20 -c put firmware/ota_basic.bin firmware.bin
```

... replace the IP with the IP of your ESP8266.

Repeat flashing should swap the boot offset between slot 0 and slot 1 (ie 0x2000 and 0x82000)

# Troubleshooting

* A crash when booting from slot 1 and flashing into slot 0, which then apparently "bricks" the device, indicates that BOOT_BIG_FLASH was not enabled in the rboot config.
