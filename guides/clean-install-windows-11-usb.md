# How to Perform a Clean Installation of Windows 11 Using a USB Drive

## Overview

This guide teaches first-time Windows users how to create Windows 11 installation media on a USB drive, start a compatible computer from that USB drive, perform a clean installation of Windows 11, complete the initial setup, and verify the installation.

A clean installation removes personal files, installed applications, and existing settings from the selected drive.

## Prerequisites

Before beginning this guide, ensure you have the following:

- A computer that meets the [Windows 11 system requirements](https://www.microsoft.com/en-us/windows/windows-11-specifications)
- Another working Windows computer with administrator access and a stable internet connection
- A blank USB flash drive with at least 8 GB of storage
- A valid Windows license or digital license for the computer
- The correct Windows edition associated with the license, such as Windows 11 Home or Pro
- A backup of all files that must be retained
- Login information and installation files for applications that will need to be reinstalled
- Access to the target computer’s manufacturer instructions for starting from a USB drive

**Warning:** Creating the installation media erases everything stored on the USB drive. The clean installation also removes personal files, applications, and settings from the selected computer drive.

## Before You Begin

This section helps the reader protect important information and prepare for the installation.

Complete the following preparations:

- Back up all personal files from the computer being erased.
- Confirm that the backup opens correctly and contains all important files.
- Record the current Windows edition, such as Windows 11 Home or Pro.
- Confirm that Windows is activated with a digital license or product key.
- Save product keys, login information, and installation files for applications that must be reinstalled.
- Download any essential network or storage drivers from the computer manufacturer and save them somewhere other than the computer being erased.
- Connect the target computer to a reliable power source.
- Disconnect unnecessary external drives and devices to reduce the chance of selecting the wrong drive.
- Review the computer manufacturer’s instructions for opening the boot menu or changing the startup order.

**Warning:** A clean installation cannot be undone after the selected drive is erased. Do not continue until all important files have been backed up and the correct installation drive has been identified.

## Create the Windows 11 Installation Media

This section explains how to create the bootable USB drive using Microsoft's Media Creation Tool.

1. Connect the blank USB flash drive to the working Windows computer.
2. Open Microsoft’s [Download Windows 11](https://www.microsoft.com/software-download/windows11) webpage.
3. Locate **Create Windows 11 Installation Media**.
4. Select **Download Now**.
5. Open the downloaded **Media Creation Tool**.
6. Select **Yes** if the **User Account Control** window appears.
7. Review the license terms and select **Accept**.
8. Confirm the selected language and edition, or clear **Use the recommended options for this PC** to change them.
9. Select **Next**.
10. Select **USB flash drive**, and then select **Next**.
11. Select the correct USB drive from the list.
12. Select **Next** to begin creating the installation media.
13. Wait while the tool downloads Windows 11 and prepares the USB drive.
14. Select **Finish** when the tool confirms that the USB flash drive is ready.
15. Safely eject the USB drive from the computer.

**Warning:** Carefully verify the selected USB drive before continuing. The Media Creation Tool erases all existing files stored on that drive.

## Start the Computer from the USB Drive

This section explains how to start the target computer using the Windows 11 installation media.

1. Confirm that the target computer is completely turned off.
2. Connect the Windows 11 installation USB drive.
3. Turn on the computer and immediately press the manufacturer’s boot-menu key repeatedly. Common keys include `F12`, `F11`, `F9`, `Esc`, and `Delete`.
4. Refer to the computer manufacturer’s instructions if the boot menu does not appear.
5. Select the USB drive from the boot menu. It may appear under the manufacturer’s name or begin with **UEFI**.
6. Press `Enter` or follow the on-screen instruction to confirm the selection.
7. Wait for the **Windows Setup** screen to appear.

**Note:** The boot-menu key and USB-drive name vary by computer manufacturer and model. Use the manufacturer’s official support instructions when identifying the correct key or option.

**Warning:** Do not select options that update the BIOS or erase a drive while opening the boot menu.

## Begin the Windows 11 Installation

This section covers the first Windows Setup screens before the reader selects an installation drive.

1. On the **Windows Setup** screen, select the preferred language, time and currency format, and keyboard or input method.
2. Select **Next**.
3. Select **Install now**.
4. If prompted for a product key, enter it and select **Next**. If the computer has a digital license, select **I don’t have a product key**.
5. If prompted, select the Windows 11 edition that matches the computer’s license.
6. Select **Next**.
7. Review the **Microsoft Software License Terms**.
8. Select **I accept the Microsoft Software License Terms**.
9. Select **Next**.
10. Select **Custom: Install Windows only (advanced)**.

**Note:** The edition selected during installation must match the computer’s license. For example, a Windows 11 Home license will not activate Windows 11 Pro.

**Warning:** Selecting **Custom: Install Windows only (advanced)** begins the clean-installation process. Existing applications, settings, and personal files will not be retained.

## Choose the Installation Location

This section explains how to select and prepare the correct internal drive for the clean installation.

**Warning:** Deleting a partition permanently removes the files stored on it. Drive numbers and layouts vary between computers. Do not delete any partition unless you have confirmed that it belongs to the intended Windows installation drive.

1. Review the drives and partitions shown on the installation-location screen.
2. Identify the internal drive where Windows is currently installed.
3. Confirm the correct drive by comparing its number, size, and partitions with the information recorded before starting.
4. Select each partition on the intended Windows drive and select **Delete**.
5. Select **OK** to confirm each deletion if prompted.
6. Continue until the intended drive appears as **Unallocated Space**.
7. Select the unallocated space on the intended drive.
8. Select **Next** or **Install** to begin installing Windows 11.
9. Wait while Windows copies files and installs the operating system.
10. Allow the computer to restart when prompted.
11. If the computer returns to the USB installation screen after restarting, remove the USB drive or select the internal drive from the boot menu.

**Note:** Windows automatically creates the system partitions it needs when installed in unallocated space.

## Complete the Windows 11 Setup

This section guides the reader through the initial setup screens that appear after Windows finishes installing.

1. Confirm the correct country or region, and then select **Yes**.
2. Confirm the correct keyboard layout, and then select **Yes**.
3. Add another keyboard layout if needed, or select **Skip**.
4. Connect to a trusted internet network when prompted.
5. Enter a name for the computer if Windows requests one.
6. Select whether the computer will be configured for personal, work, or school use if that choice appears.
7. Sign in with the appropriate Microsoft, work, or school account.
8. Follow the prompts to create or confirm a sign-in PIN.
9. Review the privacy settings and enable or disable each option according to your preferences.
10. Review any additional setup choices, such as device restoration, OneDrive, Microsoft 365, or other Microsoft services.
11. Wait while Windows finishes preparing the desktop.

**Note:** The available screens and options may vary based on the Windows 11 edition, installation version, network connection, license, and account type.

**Security reminder:** Connect only to a trusted network and review each privacy and service option before accepting it.

## Install Windows and Driver Updates

This section explains how to install current security, system, and driver updates after reaching the Windows desktop.

1. Confirm that the computer is connected to the internet.
2. Select **Start**.
3. Select **Settings**.
4. Select **Windows Update**.
5. Select **Check for updates**.
6. Allow Windows to download and install all available updates.
7. Select **Restart now** if Windows requests a restart.
8. Return to **Windows Update** after the computer restarts.
9. Select **Check for updates** again and repeat the process until no additional updates are available.
10. Select **Advanced options**.
11. Under **Additional options**, select **Optional updates**.
12. Select **Driver updates** if that category appears.
13. Choose the appropriate driver updates and select **Download & install**.
14. Restart the computer after the updates finish installing.

**Note:** If **Driver updates** does not appear, Windows Update does not currently have optional driver updates available for the computer.

If Windows Update does not provide a necessary driver, download it only from the computer or device manufacturer’s official support website.

## Verify the Installation

This section confirms that Windows is activated, updated, and recognizing the computer's hardware correctly.

1. Select **Start**.
2. Select **Settings**.
3. Select **System**.
4. Select **Activation**.
5. Confirm that the **Activation state** shows that Windows is activated.
6. Return to **System** and select **About**.
7. Confirm that the Windows edition and system information are correct.
8. Return to **Settings** and select **Windows Update**.
9. Confirm that no required updates are waiting to download or install.
10. Right-click **Start**.
11. Select **Device Manager**.
12. Review the device categories for warning icons or devices listed as unknown.
13. Test important hardware, including the internet connection, audio, display, keyboard, mouse, camera, and connected devices.
14. Restart the computer once more and confirm that Windows starts normally.

**Note:** A yellow warning icon in **Device Manager** may indicate that a device requires a driver or is not working correctly.

The installation is ready for use when Windows is activated and updated, the computer starts normally, and the necessary hardware works correctly.

## Troubleshooting

This section helps readers address common problems during or immediately after the installation.

### The Computer Does Not Start from the USB Drive

The computer may be starting from its internal drive instead of the installation media.

- Confirm the USB drive is fully connected.
- Restart the computer and open the boot menu again.
- Select the USB or **UEFI** USB option.
- Check the manufacturer's official instructions for the correct boot-menu key and USB boot settings.
- Recreate the installation media if the USB drive still does not appear.

### Windows Setup Does Not Detect the Internal Drive

Windows Setup may require a storage-controller driver or a change to a manufacturer-specific storage setting.

Do not randomly change BIOS or UEFI settings.

Check the computer manufacturer's official installation instructions and download the correct storage driver on another computer if required.

**Warning:** Changing storage-controller settings incorrectly can prevent an existing operating system from starting. Follow only the computer manufacturer’s instructions for the specific model.

### Windows Cannot Be Activated

Activation can fail if the wrong Windows edition was installed, the computer is offline, or the license is not associated with the device.

1. Connect the computer to the internet.
2. Open **Settings**.
3. Select **System**.
4. Select **Activation**.
5. Select **Troubleshoot** if it appears.
6. Confirm that the installed edition matches the license.

If activation still fails, enter a valid product key or contact Microsoft Support.

### A Device Does Not Work After Installation

The device may require a driver that Windows Update did not install.

Check **Windows Update**, including **Optional updates**, and then use the computer or device manufacturer's official support website if necessary. 

Do not download drivers from unfamiliar third-party websites.

### Windows Setup Returns After the Computer Restarts

The computer may have started from the USB drive again. 

Remove the USB drive and restart the computer. 

If necessary, use the boot menu to select the internal drive containing the new Windows installation.

## Next Steps

After completing and verifying the clean installation, consider the following next steps:

- Restore personal files from the verified backup.
- Reinstall required applications from their official sources.
- Sign in to necessary applications and services.
- Confirm that antivirus and other Windows security protections are active.
- Create a restore point after Windows, drivers, and essential applications are installed.
- Configure a regular file-backup method.
- Store the Windows 11 installation USB drive in a safe place or reformat it when it is no longer needed.
- Record the installation date, Windows edition, and any manually installed drivers for future troubleshooting.

The computer is ready for regular use after the necessary files, applications, security protections, and backup settings have been restored.