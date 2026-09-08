> [!IMPORTANT]  
> To my current knowledge it is not possible to install OpenWRT without opening the case, which seems to require permanently damaging it

Requirements:
- TFTP Server, tftp-hpa was tested
- UART Serial Console access, Baudrate 115200 8N1 (check [here](MR600v1-Opening-the-Case#uart) for the pin locations)

## Backup the stock firmware

### 1. Boot the router normally

Connect PC to router via ethernet, set tftp server to listen on that interface

### 2. Connect to the serial shell

Username: admin, Password: 1234

```bash
cat /proc/mtd # note down kernel(mtdX) and rootfs(mtdY) number, they should be mtd1 and mtd2, respectively. If not, LET ME KNOW
tftp -l /dev/mtdX -r kernel.bin -p <pc ip> # replace with your PCs IP address on the routers subnet
tftp -l /dev/mtdY -r rootfs.bin -p <pc ip>
```

Store kernel.bin and rootfs.bin somwhere safe in case you want to restore the stock firmware

## Flash image

### 1. Connect PC to Router via Ethernet

set IP to 192.168.0.5/24 and set tftp server to listen on that address

### 2. Download the initramfs and sysupgrade image

(from [here](https://github.com/sqmas/openwrt/releases/tag/mr600_test))

Put _**initramfs**_ into the tftp server root and rename it to `test.bin`, store sysupgrade image somwhere for later

### 3. Get into uboot shell

Connect to the UART port and start the router

Spam "t" in the serial connection as the router boots. If successful you should see the uboot prompt `MT7612#`
> Note: My device for some reason does not boot when the RX line is connected, so I had to press the power button and quickly connect the wire

### 4. Boot the initramfs

Run `tftpboot` followed by `bootm`

### 5. Install the sysupgrade image

Wait for the messages to quiet down, press Enter to get a shell

Transfer the image over and flash it

To configure the LTE modem in LuCI, install the `luci-proto-qmi` package

## Revert to stock

Boot into initramfs

Transfer kernel.bin and rootfs.bin into /tmp (e.g. with scp)

```bash
cat /tmp/kernel.bin /tmp/rootfs.bin > /tmp/backup.bin # order is important
mtd write -r /tmp/backup.bin firmware
```