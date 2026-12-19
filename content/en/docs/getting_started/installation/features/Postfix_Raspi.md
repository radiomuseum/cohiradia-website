---
title: "Postfix Raspberry Pi"
nav_exclude: true
_build:
  list: never
  render: always
description: "Baustein Postfix_Raspi"
---

3. Write the image to the SD card using suitable software. For Windows, [Win32Diskimager](https://win32diskimager.org/) or [Balena Etcher](https://etcher.balena.io/#download-etcher) are suitable.<br/>
Under LINUX, [Balena Etcher](https://etcher.balena.io/#download-etcher) is suitable. If you opt for directly using the command line, just type the following commands: <br/>

Read the mounted SD card partitions:

```bash
lsblk -f
```
These are listed as, e.g., sda1, sda2 or similar. Then unmount the SD devices:

```bash
sudo umount /dev/YOURSDDEVICE*
```
YOURSDDEVICE is then what your lsblk lists, in my above example 'sda'. Then change to the directory, to which you have downloaded the image file and type (YOUR_IMAGE_FILE.img being the name of the downloaded image file):

```bash
sudo dd if=YOUR_IMAGE_FILE.img of=/dev/YOURSDDEVICE bs=4M status=progress conv=fsync

```
Now the card will be written. When it's finished, sync and eject the card:

```bash
sync
sudo eject /dev/YOURSDDEVICE
```
Afterwards it can be inserted into the SD card slot of the Raspberry Pi which then should be ready for operation.


**ATTENTION: dd must be used with great caution. If you specify the wrong target, important system drives may be erased. So please check three times what you are doing!**

The images create a user `pi` with the password `pi`.

An integrated SAMBA interface allows the directory `/home/pi` to be mounted on another computer as a read/write drive:

```text
User:     pi
Password: Ras#Pi
```

This makes it very easy to transfer spectrum files and program updates for the COHI-Player. To do so, a network drive with the server address `\\[IP address of the Raspberry Pi]` must be connected on the Windows PC; enter `\\[IP address of the Raspberry Pi]\pi` as the folder (see figure, taken from a German Windows version):

![Windows dialog "Map Network Drive" with the folder \\192.168.178.115\pi](/images/Per_Samba_verbinden_image018.png)

<br/>
