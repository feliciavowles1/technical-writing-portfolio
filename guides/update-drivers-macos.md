# How to Update Drivers and Device Software in macOS

## Overview

This guide teaches first-time macOS users how to update macOS to receive current Apple hardware drivers and firmware, update device applications through the App Store, obtain necessary device software from the manufacturer’s official website, restart the Mac, and verify that the device works correctly.

macOS generally includes Apple hardware drivers and firmware with operating-system updates rather than offering a separate driver-management tool like Windows.


## Prerequisites

Before beginning this guide, ensure you have the following:

- A Mac running a supported version of macOS
- Administrator access to the Mac
- A stable internet connection
- A reliable power source or sufficient battery charge
- A backup of all important files
- The name and model of the device being updated
- Access to the device manufacturer’s official support website
- Any open work saved before beginning

**Note:** Some device-software updates require an administrator password or a restart before they take effect.

## Before You Begin

This section prepares the Mac and connected device before any updates are installed.

Complete the following preparations before beginning the update:

- Save all open work and close unnecessary applications.
- Back up all important files.
- Connect the Mac to a reliable power source.
- Confirm that the internet connection is stable.
- Record the name and model of the device being updated.
- Note the problem the device is experiencing, if the update is intended to correct a specific issue.
- Connect the device directly to the Mac when possible rather than through a hub or adapter.
- Disconnect other unnecessary external devices.
- Confirm that the device is turned on and has sufficient battery power, if applicable.

**Warning:** Do not disconnect the device, turn off the Mac, or interrupt an update while device software or firmware is being installed unless the instructions specifically tell you to do so.

## Understand How macOS Handles Drivers

This section explains why updating drivers works differently in macOS than it does in Windows.

macOS manages most Apple hardware drivers and firmware through operating-system updates rather than through a separate driver-management tool.

### Apple Hardware Drivers and Firmware

Apple includes compatible hardware drivers and firmware with macOS updates. The reader should use **Software Update** to check for these updates.

### Third-Party Device Software

Some printers, audio devices, graphics tablets, cameras, docks, and other accessories require an application, utility, firmware updater, or driver supplied by the manufacturer.

This software may be available through the **App Store** or the manufacturer’s official support website.

### System and Driver Extensions

Some third-party device software installs a system extension or driver extension that allows the device to interact with macOS.

macOS may ask the reader to approve the extension in **System Settings**. The reader should approve an extension only when it came from the expected device manufacturer.

**Warning:** Do not use generic driver-download websites or install software from an unfamiliar developer. Use **Software Update**, the **App Store**, or the device manufacturer’s official support website.

## Update macOS Using Software Update

This section explains how to install compatible macOS, Apple hardware driver, and firmware updates.

Use **Software Update** to check for Apple updates that are compatible with the Mac.

1. Select the **Apple menu** in the upper-left corner of the screen.
2. Select **System Settings**.
3. Select **General** in the sidebar.
4. Select **Software Update**.
5. Wait while the Mac checks for available updates.
6. Review the update information if an update is available.
7. Select **Update Now**, **Upgrade Now**, or **Restart Now**, depending on the option displayed.
8. Enter the administrator password if prompted.
9. Follow the instructions displayed by macOS.
10. Allow the Mac to restart and complete the update without interruption.

**Note:** **Software Update** only displays macOS updates and upgrades that are compatible with the Mac. If it reports that the Mac is up to date, no newer compatible Apple software is currently available.

**Warning:** Do not close the MacBook lid, disconnect the Mac from power, or force the Mac to restart while an update is being installed.

## Update Device Software Through the App Store

This section explains how to update device applications that were installed through the **App Store**.

Use the **App Store** to update an application supplied by a device manufacturer when the application was originally installed through the App Store.

1. Select the **Apple menu**.
2. Select **App Store**.
3. Select **Updates** in the sidebar.
4. Locate the device manufacturer’s application in the available updates.
5. Select **Update** beside the application.
6. If several appropriate updates are available, select **Update All** to install them together.
7. Enter the Apple Account password or use Touch ID if prompted.
8. Wait for the update to finish installing.
9. Open the updated application and follow any instructions for updating the connected device or its firmware.

**Note:** An application installed directly from a manufacturer’s website may not appear in the **App Store**. Use the application’s built-in update feature or the manufacturer’s official support website instead.

## Update Software from the Device Manufacturer

This section explains how to obtain device software that is not available through **Software Update** or the **App Store**.

Use the device manufacturer’s official support website when the device requires a separate driver, application, utility, or firmware updater.

1. Confirm the exact name and model of the device.
2. Confirm the macOS version installed on the Mac by selecting the **Apple menu** and then selecting **About This Mac**.
3. Open a web browser.
4. Navigate directly to the device manufacturer’s official support website.
5. Search for the exact device model.
6. Locate the **Downloads**, **Drivers**, **Software**, or **Support** section.
7. Confirm that the software supports the installed macOS version and the Mac’s processor type.
8. Download the newest compatible software from the manufacturer.
9. Open the downloaded installer or manufacturer application.
10. Review the developer name and confirm that it matches the expected manufacturer.
11. Follow the manufacturer’s installation instructions.
12. Enter the administrator password if prompted.
13. Restart the Mac if the installer requests it.

**Note:** To determine whether the Mac uses Apple silicon or an Intel processor, open **About This Mac** and review the **Chip** or **Processor** field.

**Warning:** Do not install software if the device model, macOS compatibility, processor support, or developer identity cannot be verified. Do not download drivers from an unfamiliar third-party website.

## Restart the Mac

This section explains how to restart macOS after installing driver, device-software, or firmware updates.

Restarting the Mac allows macOS to finish applying driver, device-software, and system-extension changes.

1. Save all open work.
2. Close unnecessary applications.
3. Select the **Apple menu**.
4. Select **Restart**.
5. Select **Restart** again if a confirmation window appears.
6. Wait for the Mac to restart completely.
7. Sign in to the Mac.

**Note:** Restart the Mac even if macOS does not prompt you, especially after installing firmware, system extensions, or software for audio, display, network, storage, or input devices.

## Verify the Update

This section confirms that the device is recognized and works correctly after the update.

After the Mac restarts, test the device and confirm that the expected software or firmware is installed.

1. Connect or turn on the updated device if necessary.
2. Test the device to confirm that it works correctly.
3. Open the device manufacturer’s application or utility if one is installed.
4. Review the application, driver, or firmware version shown in the manufacturer’s software.
5. Confirm that the displayed version matches the update that was installed.
6. Press `Command + Space` to open **Spotlight**.
7. Enter `System Information`.
8. Select **System Information** from the search results.
9. Select the appropriate hardware category in the sidebar, such as **USB**, **Thunderbolt/USB4**, **Audio**, or **Graphics/Displays**.
10. Confirm that the connected device appears and displays the expected information.
11. Test the original problem again if the update was installed to resolve a specific issue.

**Note:** The available categories and device information vary depending on the Mac model, macOS version, connection type, and device.

The update was successful if the device is recognized, the expected software or firmware version is installed, and the device works correctly.

## Troubleshooting

This section helps readers resolve common problems with macOS and third-party device updates.

### No macOS Updates Are Available

**Software Update** only displays updates and upgrades that are compatible with the Mac.

Confirm that the Mac is connected to the internet and check **Software Update** again. If the Mac reports that it is up to date, no newer compatible Apple software is currently available.

### The Device Application Does Not Appear in the App Store

Applications installed directly from a manufacturer’s website may not appear under **Updates** in the **App Store**.

Open the application and look for a built-in update option. If one is not available, visit the device manufacturer’s official support website and search for the exact device model.

### The Software Is Not Compatible with macOS

Older device software may not support the installed macOS version or the Mac’s processor type.

Confirm the following:

- The exact device model
- The installed macOS version
- Whether the Mac uses Apple silicon or an Intel processor
- The operating-system and processor requirements listed by the manufacturer

**Warning:** Do not install software that does not list support for the Mac’s configuration.

### macOS Displays a System Extension Alert

Some third-party device software requires a system extension or driver extension.

1. Confirm that the extension came from the expected device manufacturer.
2. Follow the manufacturer’s official installation instructions.
3. Open **System Settings**.
4. Select **General**.
5. Select **Login Items & Extensions**.
6. Review the available extension settings.
7. Approve or enable the extension only if the developer and software are trusted.
8. Restart the Mac if prompted.

**Warning:** Do not reduce the Mac’s security settings or approve an unfamiliar system extension without verified instructions from the device manufacturer or Apple Support.

### The Device Is Not Recognized After the Update

- Disconnect and reconnect the device.
- Confirm that the device is turned on and has sufficient battery power.
- Connect the device directly to the Mac instead of using a hub or adapter.
- Try another compatible cable or port.
- Restart the Mac.
- Open **System Information** and check the appropriate hardware category.
- Check the manufacturer’s official support instructions for additional troubleshooting.

### The Update Fails to Install

The update may fail because of an unstable internet connection, insufficient storage, incompatible software, or a damaged download.

- Confirm that the internet connection is stable.
- Confirm that the Mac has sufficient available storage.
- Restart the Mac.
- Download the update again from the original official source.
- Confirm that the software supports the installed macOS version and processor type.
- Contact the device manufacturer if the installation continues to fail.

## Next Steps

After updating and verifying the device software, consider the following next steps:

- Keep macOS current through **Software Update**.
- Enable automatic updates for macOS and **App Store** applications.
- Keep device applications and firmware current using the manufacturer’s official software.
- Record the device model, software version, firmware version, and update date for future troubleshooting.
- Save the manufacturer’s official support page for devices that require regular updates.
- Remove downloaded installers that are no longer needed.
- Review installed system and driver extensions periodically.
- Maintain regular backups of important files.

The Mac and connected device are ready for regular use when macOS is current, the device is recognized, and the necessary software or firmware works correctly.
