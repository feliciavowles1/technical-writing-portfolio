# How to Update Device Drivers in Windows 11

## Overview

This guide teaches first-time Windows 11 users how to check for driver updates, update a specific driver through Device Manager, and confirm that the update was successful.

## Prerequisites

Before beginning this guide, ensure you have the following:

- A computer running Windows 11
- A stable internet connection
- Administrator access to the computer
- Permission to install driver updates
- Any open work saved before beginning

## Before You Begin

This section prepares the reader before any changes are made to drivers.

Please complete the following preparations prior to beginning: 

- Save all open work and close unnecessary applications.
- Connect the computer to a reliable power source.
- Confirm that the internet connection is stable.
- Disconnect unnecessary external devices.
- Note which device is experiencing problems, if updating a driver to troubleshoot a specific issue.

**Warning:** Do not turn off or restart the computer while a driver update is being installed unless Windows instructs you to do so.

## Update Drivers Using Windows Update

Windows Update installs recommended drivers automatically and may offer other drivers as optional updates.

1. Select **Start**.
2. Select **Settings**.
3. Select **Windows Update**.
4. Select **Advanced options**.
5. Under **Additional options**, select **Optional updates**.
6. Select **Driver updates** to expand the available drivers.
7. Select the driver updates you want to install.
8. Select **Download & install**.
9. Wait for Windows to finish installing the selected updates.

**Note:** If Driver updates does not appear, Windows Update does not currently have any optional driver updates available for the computer.

## Update a Driver Using Device Manager

This secondary method allows you to search for a driver update for a specific device in Device Manager.

1. Right-click **Start**.
2. Select **Device Manager**.
3. Select the arrow beside the category containing the device. For example, select the arrow beside **Display adapters** for a graphics device.
4. Right-click the device you want to update.
5. Select **Update driver**.
6. Select **Search automatically for drivers**.
7. Follow any instructions displayed by Windows.
8. Select **Close** after the search or installation finishes.

**Note:** If Windows does not find a newer driver, select **Search for updated drivers on Windows Update** and follow the steps in the previous section.

## Restart the Computer

This section explains how to restart Windows after installing driver updates.

1. Save any open work.
2. Select **Start**.
3. Select **Power**.
4. Select **Restart**.
5. Wait for Windows to restart completely.

**Note:** Restart the computer even if Windows does not prompt you, especially when updating display, audio, network, or chipset drivers.

## Verify the Driver Update

This section confirms that the selected device works correctly after the update.

After Windows restarts, check the device and confirm its driver information using the following steps.

1. Test the updated device to confirm that it works correctly.
2. Right-click **Start**.
3. Select **Device Manager**.
4. Select the arrow beside the category containing the updated device.
5. Right-click the device.
6. Select **Properties**.
7. Select the **Driver** tab.
8. Review the **Driver Date** and **Driver Version** fields.
9. Select **OK** to close the window.

The update was successful if the device works correctly and Device Manager shows the expected driver information.

## Troubleshooting

This section helps readers resolve common problems with driver updates.

### No Optional Driver Updates Are Available

Windows Update may not have a newer optional driver available. Try Device Manager or visit the computer or device manufacturer's official support website. Do not download drivers from unfamiliar third-party websites.

### Windows Cannot Find a Newer Driver

The installed driver may already be the newest version available through Windows. Check the manufacturer's official support website if the device still does not work correctly. 

### The Device Does Not Work After the Update

Restart the computer and test the device again. If the problem continues, use the **Roll Back Driver** option from the device's **Properties** window under the **Driver** tab.

**Note:** **Roll Back Driver** may be unavailable if Windows did not retain the previous driver.

### The Driver Update Fails to Install

Confirm that the computer has a stable internet connection and enough available storage, restart Windows, and try the update again. If the failure continues, use the official support website for the computer or device manufacturer.

## Next Steps

The reader can now update and verify drivers using Windows Update and Device Manager. 
Possible next steps are:

- Check Windows Update regularly for system and driver updates.
- Create a restore point before manually installing a driver from a manufacturer’s website.
- Keep a record of the driver version when troubleshooting recurring hardware problems.
- Visit only the computer or device manufacturer’s official support website when a driver is unavailable through Windows.
- Learn how to roll back or reinstall a driver if an update causes problems.


