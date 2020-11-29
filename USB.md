# USB

## USB Basics

- Endpoint: bucket/pipe to *either* send *or* receive data
  - Control Endpoints: for configuration
  - Interrupt Endpoints
  - Bulk Endpoints
  - Iscochronous Endpoints
  - Endpoint 0: special
- Interface: can bundle a number of endpoints
- Descriptors
  - Device Descriptor: describes the entire device
    - Device Class
    - Device Sub Class
    - Device Protocol
    - Device Identification by Vendor ID (VID) and Product ID (PID)
    - Device Serial Number
  - Configuration Descriptor(s): describe(s) specific configuration(s) of the device
  - String Descriptors for device name, manufacturer, etc.
- USB Classes
  - Defines how certain devices interact
  - Provide standard interfaces
- USB Speed: Low, Full, High Speed

***TBC***



## Mass boot mode

Boot the pen in mass boot mode. This can either be done by entering it at startup by setting the right GPIO levels or with **snowbirdopter**:

```
$ snowbirdopter -c exec -f ./examples/boot_redirect/out.bin -a 08010000
(...)
[INFO] Read from serial: b'Boot mode register: 02000001. Boot will be redirected. Which bode mode to use?
       m/M=massboot, u/U=usbboot, s/S=SPI flash boot, n/N=NAND flash boot (default).\n'
[INFO] Executing binfile succeeded.
$ snowbirdopter -c txbrxl -b m -a 0
[DEBUG] Serial port device name: '/dev/ttyUSB0'
[INFO] Tx: b'm'
[INFO] Read from serial: b'Trying to boot via massboot.\n'
[INFO] Transceiving byte succeeded.
```

Now plug the tiptoi pen's USB port in.
Use `sudo lsusb -s <bus>:<port> -v` to show detailed information.

Number of interfaces: 1

Interface Descriptor:

- Interface Class: Mass Storage (0x8)
- Interface Sub Class:
  - in general standing for the industry standard command set transported by the interface
  - here: SCSI transparent command set (0x6)
- Interface Protocol: 80 (Bulk Only)

Number of endpoints (in that single interface): 3

- Endpoint 1 (address 0x01): OUT, Bulk Transfer (max. 64 bytes)
- Endpoint 2 (address 0x82): IN, Bulk Transfer (max. 64 bytes)
- Endpoint 3 (address 0x83): IN, Interrupt Transfer (max. 64 bytes)



Excerpt from `dmesg`:

```
[ 4078.490490] usb 1-1.2: new full-speed USB device number 5 using ehci-pci
[ 4078.587119] usb 1-1.2: config 1 interface 0 altsetting 0 endpoint 0x83 has an invalid bInterval 0, changing to 10
[ 4078.587130] usb 1-1.2: New USB device found, idVendor=04d6, idProduct=038d
[ 4078.587135] usb 1-1.2: New USB device strings: Mfr=0, Product=0, SerialNumber=0
[ 4078.589084] usb-storage 1-1.2:1.0: USB Mass Storage device detected
[ 4078.589373] scsi host7: usb-storage 1-1.2:1.0
(...)
[ 4079.588585] scsi 7:0:0:0: Direct-Access   ANYKA    STORAGE BOOT     6168 PQ: 0 ANSI: 0
[ 4079.589860] scsi 7:0:0:1: Direct-Access   ANYKA    STORAGE BOOT     6168 PQ: 0 ANSI: 0
[ 4079.591497] sd 7:0:0:0: Attached scsi generic sg2 type 0
[ 4079.592309] sd 7:0:0:1: Attached scsi generic sg3 type 0
[ 4079.598916] sd 7:0:0:0: [sdc] Attached SCSI removable disk
[ 4079.600515] sd 7:0:0:1: [sdd] Attached SCSI removable disk
(...)
```



### SCSI

We need to dig deeper into the SCSI:

SCSI protocol:

- is a big-endian peer-to-peer packet based protocol
- SCSI commands are 6, 10, 12, or 16 bytes long, often followed by an associated data payload
- SCSI commands can be transported over just about any kind of bus, and are the default protocol for storage devices attached to USB (and others)



#### Linux SCSI subsystem

consists of three layers: upper, mid and low layer

***TBC***



#### `lsscsi` command

List information about SCSI devices in Linux:

```
$ lsscsi -g
(...)
[7:0:0:0]    disk    ANYKA    STORAGE BOOT     6168  /dev/sdc   /dev/sg2 
[7:0:0:1]    disk    ANYKA    STORAGE BOOT     6168  /dev/sdd   /dev/sg3 
```

- The argument `-g` stands for "generic", see description of 7th column.
- 1st column: represents SCSI host, channel, target number an LUN tuple. It is placed in brackets and each element is colon separated.
- 2nd column: SCSI peripheral type ("disk")
- 3rd column: vendor name ("ANYKA")
- 4th column: model name ("STORAGE BOOT")
- 5th column: revision string ("6168")
- 6th column: primary device node name ("/dev/sd[c|d]"), 
  associated with the upper level SCSI driver ("sd" for disks)
- 7th column: SCSI generic device node name ("/dev/sg[2|3]")



More verbose output, and also in "classic mode":

```
$ lsscsi -c -g -s -v -L
(...)
Host: scsi7 Channel: 00 Target: 00 Lun: 00
  Vendor: ANYKA    Model: STORAGE BOOT     Rev: 6168
  Type:   Direct-Access                    ANSI SCSI revision: ffffffff
  /dev/sg2
  device_blocked=0
  iocounterbits=32
  iodone_cnt=0x3c5
  ioerr_cnt=0x3c4
  iorequest_cnt=0x3c5
  queue_depth=1
  queue_type=none
  scsi_level=0
  state=running
  timeout=30
  type=0
  dir: /sys/bus/scsi/devices/7:0:0:0
Host: scsi7 Channel: 00 Target: 00 Lun: 01
  Vendor: ANYKA    Model: STORAGE BOOT     Rev: 6168
  Type:   Direct-Access                    ANSI SCSI revision: ffffffff
  /dev/sg3
  device_blocked=0
  iocounterbits=32
  iodone_cnt=0x3c5
  ioerr_cnt=0x3c4
  iorequest_cnt=0x3c5
  queue_depth=1
  queue_type=none
  scsi_level=0
  state=running
  timeout=30
  type=0
  dir: /sys/bus/scsi/devices/7:0:0:1
```

Note: we can also see the devices calling `cat /proc/scsi/scsi` (but that doesn't provide more info, so it's omitted here).



What else can we do?

```
$ sudo lshw -C disk
  *-disk:0                
       description: SCSI Disk
       product: STORAGE BOOT
       vendor: ANYKA
       physical id: 0.0.0
       bus info: scsi@7:0.0.0
       logical name: /dev/sdc
       version: 6168
       capabilities: removable
       configuration: logicalsectorsize=512 sectorsize=512
     *-medium
          physical id: 0
          logical name: /dev/sdc
  *-disk:1
       description: SCSI Disk
       product: STORAGE BOOT
       vendor: ANYKA
       physical id: 0.0.1
       bus info: scsi@7:0.0.1
       logical name: /dev/sdd
       version: 6168
       capabilities: removable
       configuration: logicalsectorsize=512 sectorsize=512
     *-medium
          physical id: 0
          logical name: /dev/sdd
```



Let's try to read from the device, or find partitions, et cetera:

```
$ sudo fdisk -l /dev/sdc
fdisk: cannot open /dev/sdc: No medium found
```



Let's read:

```
$ sudo sg_read if=/dev/sg2 bs=512 count=1
sg_read: device not ready
Some error occurred,  remaining block count=1
0+0 records in
```



Another attempt:

```
$ sudo cat /dev/sdc
cat: /dev/sdc: No medium found
```



And...

```
$ sudo dd if=/dev/sdc of=dump.dat bs=512 count=1
dd: failed to open '/dev/sdc': No medium found
```



What about...

```
$ sudo smartctl -d scsi --all /dev/sg2
smartctl (...)
Copyright (C) 2002-16, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF INFORMATION SECTION ===
Vendor:               ANYKA
Product:              STORAGE BOOT
Revision:             6168
Device type:          disk
Local Time is:        Mon Dec 30 20:22:27 2019 CET
NO MEDIUM present on device
A mandatory SMART command failed: exiting. To continue, add one or more '-T permissive' options.
```



Let's switch back to the low level/ generic driver:

SCSI disk driver vs. SCSI generic driver: The SCSI disk driver (sd), once device initialization is complete, only sends SCSI *READ* and *WRITE* commands.



Using the sg driver utilities:

```
$ sudo sginfo /dev/sg2

INQUIRY response (cmd: 0x12)
----------------------------

Device Type                        0
Vendor:                    ANYKA
Product:                   STORAGE BOOT
Revision level:            6168
```



Try to read again:

```
$ sudo sgm_dd if=/dev/sg2 bs=512 count=1
sg_read failed, skip=0
Some error occurred,  remaining block count=1
0+0 records in
0+0 records out
```



The fundamental SCSI command whose support is mandatory for all SCSI devices is *INQUIRY*. Short version with response printed as hex:

```
$ sudo sg_inq /dev/sg2 -H
 00     00 80 00 00 29 00 00 00  41 4e 59 4b 41 20 20 20    ....)...ANYKA   
 10     53 54 4f 52 41 47 45 20  42 4f 4f 54 20 20 20 20    STORAGE BOOT    
 20     36 31 36 38                                         6168
```



Let's go more verbose:

```
$ sudo sg_inq /dev/sg2 -vvvv
found bsg_major=249
open /dev/sg2 with flags=0x800
    inquiry cdb: 12 00 00 00 24 00 
      duration=0 ms
    inquiry cdb: 12 00 00 00 2e 00 
      duration=4 ms
    inquiry: pass-through requested 46 bytes (data-in) but got 36 bytes
    inquiry cdb: 12 01 80 00 fc 00 
      duration=0 ms
    inquiry: pass-through requested 252 bytes (data-in) but got 36 bytes
fetch_unit_serial_num: bad sn VPD page
standard INQUIRY:
  PQual=0  Device_type=0  RMB=1  LU_CONG=0  version=0x00  [no conformance claimed]
  [AERC=0]  [TrmTsk=0]  NormACA=0  HiSUP=0  Resp_data_format=0
  SCCS=0  ACC=0  TPGS=0  3PC=0  Protect=0  [BQue=0]
  EncServ=0  MultiP=0  [MChngr=0]  [ACKREQQ=0]  Addr16=0
  [RelAdr=0]  WBus16=0  Sync=0  [Linked=0]  [TranDis=0]  CmdQue=0
    length=46 (0x2e), but only fetched 36 bytes   Peripheral device type: disk
 Vendor identification: ANYKA   
 Product identification: STORAGE BOOT    
 Product revision level: 6168
```

Let's have a look at the (already verbose) output:

In the very beginning "cdb" is mentioned. CDB is the SCSI *Command Descriptor Block*.

The first byte of the CDB contains an operation code. The operation code consists of a group code (the 3 most significant bits) and of a command code (the remaining 5 least significant bits).

0x12 = 0b0001'0010:

The group code determines the length of the CDB, where 0b000 means "(fixed length) 6 byte commands". 

The operation code 0x12 stands for the INQUIRY command. The fourth and the fifth bytes determine the allocation length.

The length can be handed over to the command line tool with the `--len` argument, e.g.:

```
$ sudo sg_inq /dev/sg2 --len=38 -vvvvv
found bsg_major=249
open /dev/sg2 with flags=0x800
    inquiry cdb: 12 00 00 00 26 00 
      duration=4 ms
    inquiry: pass-through requested 38 bytes (data-in) but got 36 bytes
standard INQUIRY:
  PQual=0  Device_type=0  RMB=1  LU_CONG=0  version=0x00  [no conformance claimed]
  [AERC=0]  [TrmTsk=0]  NormACA=0  HiSUP=0  Resp_data_format=0
  SCCS=0  ACC=0  TPGS=0  3PC=0  Protect=0  [BQue=0]
  EncServ=0  MultiP=0  [MChngr=0]  [ACKREQQ=0]  Addr16=0
  [RelAdr=0]  WBus16=0  Sync=0  [Linked=0]  [TranDis=0]  CmdQue=0
    length=46 (0x2e), but only fetched 36 bytes   Peripheral device type: disk
 Vendor identification: ANYKA   
 Product identification: STORAGE BOOT    
 Product revision level: 6168
```

So it seems, that we do not get more than 36 bytes out of the device. The SCSI Commands Reference Manual says "(...) standard INQUIRY data (see table 59) shall contain at least 36 bytes", so this seems to be okay.

After the pen has started in the mass boot mode, the following data is received via the serial interface:

```
00000000 52 30 72 47 30 52 30 72   41 30 72 47 30 30 72 43  R0rG0R0rA0rG00rC
00000010 30 72 43 30 30 30 30 30   72 38 30 30 72 6D 30 31  0rC00000r800rm01
00000020 31 31 31 31 31 31 31 31   31 31 31 31 31 31 31 31  1111111111111111
00000030 31 31 31 31 31 31 31 31   31 31 31 31 31 31 31 31  1111111111111111
(...)
```

Where `0x31` is continuously read in packs of 4 bytes about every 2 seconds. And also as single byte when sending an *INQUIRY* command via SCSI.

Using raw SCSI operations, the following commands lead to the following results:

| Command                           | Description                                                  | Reaction                                                     |
| --------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `0x12`                            | INQUIRY (ch. 3.6.1)                                          | Response is at 0x6310 (length 0x24=36d)                      |
| `0x03`                            | REQUEST SENSE                                                | Response is at 0x6334 (length is 0x12=18d)                   |
| `0x1E` / `0x00`                   | non-standard?                                                | **Command fails; unknown functionality**                     |
| `0x1A` / `0x25` / `0x23` / `0x28` | MODE SENSE (ch. 3.11),<br />READ CAPACITY,<br />0x23 = non-standard(?),<br />READ (10) | **Command fails; unknown functionality**                     |
| `0xF1`                            | non-standard?                                                | See below                                                    |
| none of those listed above        | N/A                                                          | Output "UFI = 000000<OpCode>" is written via serial interface |

It seems the specific tiptoi provides specific functions via the `0xF1` proprietary/non-standard op code. The byte following the SCSI op code `0xF1` is a parameter byte defining one of the following operations (see table below).

(The bytes `0xYY` mark padding bytes that are ignored, but they may be required to get 6 byte SCSI commands. When they are given in square brackets `[`/`]`, they are optional. Multi-byte values must be provided in little endian.)

| Parameter<br />byte | Following parameter bytes                                    | Actions                                                      |
| ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `0x01`              | `0xYY 0xYY 0xYY 0xYY`                                        | **ID**<br />- Output via SCSI: "ANYKA DESIGNE"<br />- Output via serial: "id\n" |
| `0x1F`              | `0xYY 0xYY 0xYY`  `<32-bit address>`  `<32-bit value>`       | **Set value**<br />- Sets `<value>` at `<address>`<br />- No output via SCSI<br />- Output via serial: "`\nA: <address> V: <value>`" |
| `0x3C`              | `0xYY 0xYY 0xYY 0xYY`                                        | **Download finish**<br />- Internal command structure is reset<br />- No output via SCSI<br />- Output via serial: "`donwload finish.\n`" (sic!) |
| `0x3F`              | `0xYY 0xYY 0xYY`  `<32-bit address>`  `<32-bit value>` `[[0x68] 0xYY 0xYY]` | **Download** <br />- The address is the start address for the download memory section (to the pen)<br />- The value represents the download length (in bytes)<br />- If the byte `0x68` is appended, debug output appears via serial (verbosity flag): "`\nA: <address> L: <value>\n1f`"<br />- Download data must be provided via SCSI |
| `0x7F`              | `0xYY 0xYY 0xYY` `<32-bit address>`  `<32-bit value>` `[0x88/0xYY [0xYY 0xYY]]` | **Upload/Dump**<br />- The `<address>` is the start address for the dump memory section (from the pen)<br />- The `<value>` is the length *or* number of bytes to be dumped (should be multiple of 64 bytes)<br />- If the byte `0x88` is appended, debug output appears via serial (verbosity flag): "`\nupload. A: <address> L: <value>\n`"<br />- Dump is provided via SCSI |
| `0x9F`              | `0xYY 0xYY 0xYY` `<32-bit address>`                          | **Go**<br />- The program counter (PC) will be loaded with `<address>`, i.e. jump/branch/call |


## USB boot mode

Boot the pen in USB boot mode. This can either be done by entering it at startup by setting the right GPIO levels or with **snowbirdopter** (or via mass boot mode).

**TBC**

Now plug the tiptoi pen's USB port in.
Use `sudo lsusb -s <bus>:<port> -v` to show detailed information.

Vendor specific USB class with 1 configuration.

Number of interfaces in that configuration: 1

Interface Descriptor:

- Interface Class: Vendor Specific (255)
- Interface Sub Class: Vendor Specific (255)

Number of endpoints (in that single interface): 3

- Endpoint 1 (address 0x01): OUT, Bulk Transfer (max. 64 bytes)
- Endpoint 2 (address 0x82): IN, Bulk Transfer (max. 64 bytes)
- Endpoint 3 (address 0x83): IN, Interrupt Transfer (max. 64 bytes)



Excerpt from `dmesg`:

```
[12535.914727] usb 3-1: new full-speed USB device number 21 using xhci_hcd
[12536.043836] usb 3-1: config 1 interface 0 altsetting 0 endpoint 0x83 has an invalid bInterval 0, changing to 10
[12536.043847] usb 3-1: New USB device found, idVendor=04d6, idProduct=0665
[12536.043852] usb 3-1: New USB device strings: Mfr=0, Product=0, SerialNumber=0
[12536.044150] usb 3-1: ep 0x83 - rounding interval to 64 microframes, ep desc says 80 microframes
```

**TBC**


## Ressources

- https://www.kernel.org/doc/html/v4.13/driver-api/scsi.html
- http://sg.danny.cz/scsi/lsscsi.html
- https://www.technovelty.org/linux/what-actually-happens-when-you-plug-in-a-usb-device.html
- http://sg.danny.cz/sg/p/sg_v3_ho.html
- SEAGATE SCSI Commands Reference Manual, Rev. J