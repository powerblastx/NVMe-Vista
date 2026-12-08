# NVMe-Vista A polled nvme storage driver for Windows XP, Vista, and 7

Any brand of NVMe SSD: the drivers match the standard NVMe device class
(PCI\CC_010802), not a vendor or model, and read everything (sector size,
capacity, register layout) from the drive itself.

Version 1.0 Beta

Why a Polled Driver?
==================================================
Other NVMe drivers for Vista/7 (OFA nvme.sys, Microsoft stornvme) rely on
interrupts. On many newer machines those never arrive on Vista/7 (0x7B at boot)
or the legacy interrupt line locks the machine up after a minute or two.
nvmepoll.sys never uses interrupts - it waits for each command to finish.

<img width="461" height="123" alt="image" src="https://github.com/user-attachments/assets/7654d48d-c0c2-45f8-a6e2-c5e14e0c2b9d" />


Prerequisites
==================================================
- Windows Vista/7 64-bit (XP untested but will work soon)
- The NVMe drive must be visible as a normal NVMe controller. Many laptops
  ship with SATA/NVMe set to "RAID On" / Intel RST / Intel VMD, which hides
  the NVMe behind Intel's RAID controller. Set it to AHCI in the BIOS.
- The drivers are unsigned: press F8 > "Disable Driver Signature Enforcement"
  every boot or enable testsigning and or nointegritychecks on the BCD.

Installation Steps from WinPE
==================================================
1. Put Vista/7 on the NVMe (e.g. DISM /Apply-Image), or use an existing install.
2. Go to this folder and run, with the letter PE gave the partition:
       ``INSTALL_NVMe.cmd C (Replace C with your drive letter)``
   It checks that it really is Vista/7 x64 before changing anything
   (add "``force``" to install anyway).
3. Create / keep your boot entry as usual and boot with F8 > Disable Driver
   Signature Enforcement.

Installing Vista/7 with Setup (install media)
==================================================
To install Vista/7 onto an NVMe drive with the normal Vista/7 Setup, the install
media needs three things (mount each image with DISM, e.g. to C:\mnt):

1. install.wim - every index you want to install:
       ``INSTALL_NVMe.cmd <mounted image>``
   so the installed Vista/7 boots from the NVMe.
2. boot.wim index 2 (Setup) - so Setup can see the drive:
       ``INSTALL_NVMe.cmd <mounted image> force``
   ("force" because Windows PE has no SysWOW64, so the 64-bit check fails.)
3. boot.wim index 2 - so Setup accepts the drive: copy the folder
   setup\NVMe_LoadDriver to the root of the image (it becomes
   X:\NVMe_LoadDriver) and setup\autounattend.xml to the root of the image.
   Without this, Setup says "Windows needs the driver for device [NVM Express
   Controller]". Setup's own "Load Driver" button cannot be used: it hides
   unsigned drivers.

The installer takes a drive letter, so give the mounted folder one first:
       ``subst M: C:\mnt
       INSTALL_NVMe.cmd M
       subst M: /d``

Other Commands: (Replace C with actual drive)
==================================================
   ``INSTALL_NVMe.cmd C status``   -  show what is installed (changes nothing)
   ``INSTALL_NVMe.cmd C remove``   -  undo (switches back to nvme.sys if present)
   ``INSTALL_NVMe.cmd C nobridge`` -  install without the bridge interrupt tweak
   ``INSTALL_NVMe.cmd C force``    -  install even if the version / 64-bit checks
                                  fail (warns instead of stopping)

What It Installs
==================================================
nvmepoll.sys -  polled NVMe storage driver (boot start)
nvmehelp.sys -  boot-start helper, every 2 seconds:
               - PCIe link power saving (ASPM) off on the NVMe and its port
               - stops PCI bridges / root ports raising their own interrupts,
                 so nothing can hold the NVMe's shared interrupt line stuck
                 (skipped with "nobridge")
               - keeps Plug and Play from "finishing installing" the NVMe with
                 no driver on first boot (that would unload the boot disk)
Registry (Vista/7's only): boot-disk table -> nvmepoll; nvme / stornvme /
simonvme disabled; saved drive letters cleared (rebuilt on first boot);
crash dumps and hibernation off (nvmepoll cannot write them).

"nobridge"
The bridge tweak was needed on the Latitude 5500. It also turns off PCIe
hot-plug and wake interrupts on bridges/root ports, so on some machines
hot-plug (e.g. Thunderbolt devices) or wake-from-device may stop working.
If that happens, or Vista/7 freezes only with this kit, try:
   INSTALL_NVMe.cmd C nobridge
(It sets HKLM\SYSTEM\CurrentControlSet\Services\nvmehelp\Parameters
 QuietBridges = 0; 1 or missing = on.)

Limits
==================================================
- One command at a time: lower peak speed than a full NVMe driver.
- Namespace 1 only, 128 KB per transfer, 512 B - 4 KB sectors.
- No crash dumps, no hibernation. Sleep works.

This driver was made with the Asssitance of Claude AI on Opus 5.5.

Thanks! - PBX Software
www.powerblastx.com/software

