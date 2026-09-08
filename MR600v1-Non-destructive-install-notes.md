> [!CAUTION]
> It is currently not possible to install OpenWRT on this device without opening up the case, for installation instructions check [[MR600v1 Installation]] 
>
> DO NOT RUN THE COMMANDS BELOW UNLESS YOU KNOW WHAT YOU ARE DOING

For reverse engineering you can download the official firmware from TP-Link and extract the rootfs using binwalk.

The firmware update upload function in the web interface checks the files signature against a hardcoded RSA key, so it's not possible to upload something else.

If a way to gain remote shell access is found, installing the image would be possible directly.

The script at https://github.com/sta-c0000/tpconf_bin_xml is able to decrypt and encrypt the settings export from the device, but from my brief testing I was not able to start a telnet server using it.

Once you gain shell access and backup the stock firmware you could probably flash the image like this:

```bash
cd /tmp
tftp -r flash_eraseall -g 192.168.1.5
tftp -r factory.bin -g 192.168.1.5
./flash_eraseall /dev/mtd1
head -c 2097152 factory.bin > /dev/mtdblock1
./flash_eraseall /dev/mtd2
tail -c +2097153 factory.bin > /dev/mtdblock2
reboot
```

The stock firmware does not include a flash erasing utility, so you would need to transfer a statically linked mipsel build of flash_eraseall or similar.

In the stock firmware there is a split into a kernel partition and a rootfs partition, which is combined into one unified firmware partition in openwrt. So simply flashing the image in two parts should work since it ends up in continuous memory anyways.

The kernel and rootfs partitions are 0x200000 (2097152) and 0xda0000 bytes big, respectively, which adds up to the 0xfa0000 bytes of the openwrt firmware partition.