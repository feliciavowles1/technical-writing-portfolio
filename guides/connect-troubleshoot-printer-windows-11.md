# How to Connect and Troubleshoot a Printer in Windows 11

## Overview

This guide teaches first-time Windows 11 users how to connect a USB, Wi-Fi, or Ethernet printer, add the printer through Windows Settings, set the default printer and print a test page, restart the Print Spooler, clear a stuck print queue, update the printer driver, and resolve common printer errors.

These instructions apply to printers supported by Windows 11, but some setup and troubleshooting steps may vary by printer manufacturer and model.

## Prerequisites

Before beginning this guide, ensure you have the following:

- A computer running Windows 11
- Administrator access to the computer
- A printer that supports Windows 11
- The printer’s power cable
- A compatible USB cable for a USB connection, if applicable
- Access to the Wi-Fi network name and password for a wireless connection, if applicable
- An Ethernet cable and available network port for a wired network connection, if applicable
- A stable internet connection
- Access to the printer manufacturer’s official support website
- Paper and ink or toner for printing a test page
- Any open work saved before beginning

**Note:** Some printers require setup software or a mobile application from the manufacturer before they can connect to a Wi-Fi network. Review the printer manufacturer’s official setup instructions for the specific model.

## Before You Begin

This section prepares the printer, computer, and network before the connection begins.

Complete the following preparations before connecting the printer:

- Save all open work and close unnecessary applications.
- Place the printer near the computer or network equipment.
- Connect the printer to a reliable power source.
- Load paper into the printer.
- Install ink or toner according to the manufacturer’s instructions.
- Remove all packing materials, protective tape, and shipping locks from a new printer.
- Confirm that the printer does not display a paper jam, low-ink, low-toner, or other hardware error.
- Turn on the printer.
- Confirm that the computer is connected to the correct network if using Wi-Fi or Ethernet.
- Record the printer’s name and model number.
- Review the manufacturer’s setup instructions for the specific printer model.

**Warning:** Do not connect a USB printer until instructed by Windows or the manufacturer’s installation software. Connecting it too early may cause Windows to install an incorrect or incomplete driver.

## Understand the Printer Connection Types

This section explains the three connection types covered in the guide.

Choose the connection type supported by the printer and appropriate for the computer or network.

### USB Connection

USB connection connects the printer directly to one computer using a compatible USB cable. It is usually the simplest option and does not require the printer to join a network.

The printer normally remains available only to the connected computer unless printer sharing is configured separately.

### Wi-Fi Connection

Wi-Fi printer connects wirelessly to the local network. Computers connected to the same network can locate and use the printer after it has been added in Windows.

The printer must be connected to the correct Wi-Fi network using its control panel, manufacturer application, or setup software.

### Ethernet Connection

Ethernet printer connects directly to a router, network switch, or wall network port using an Ethernet cable. Computers on the same network can locate and use it.

Ethernet usually provides a stable connection but requires the printer to be close enough to an available network port.

**Note:** Some printers support more than one connection type. Use only one primary connection method during the initial setup to reduce the chance of duplicate printer entries in Windows.

## Prepare the Printer

This section explains how to complete the printer’s initial hardware setup before connecting it to Windows.

Complete the printer’s initial setup and confirm that it is ready to accept a connection.

1. Turn on the printer.
2. Wait for the printer to finish its startup process.
3. Follow the instructions on the printer’s display to select the language, country or region, date, and time if prompted.
4. Confirm that paper is loaded correctly.
5. Confirm that the ink or toner is installed correctly.
6. Clear any hardware error displayed by the printer.
7. Locate the printer’s **Network**, **Wireless**, **Wi-Fi**, or **Connection** settings if using a network connection.
8. Install the manufacturer’s official setup application on the computer or mobile device if the printer requires it.
9. Keep the printer turned on and ready while completing the connection.

**Note:** Printer controls and setup menus vary by manufacturer and model. Follow the manufacturer’s official instructions when the printer displays options that are not covered in this guide.

**Warning:** Do not reset the printer’s network settings unless the existing configuration is incorrect or the manufacturer’s troubleshooting instructions require a reset. A network reset removes saved connection information.

## Connect the Printer to the Computer or Network

This section explains how to establish the physical or network connection before adding the printer in Windows.

Follow only the instructions for the connection type selected for the printer.

### Connect Using USB

1. Confirm that the printer is turned on.
2. Connect the correct end of the USB cable to the printer.
3. Connect the other end directly to an available USB port on the computer.
4. Wait while Windows detects the printer.
5. Follow any setup instructions displayed by Windows or the manufacturer’s software.

**Note:** Avoid connecting the printer through a USB hub during the initial setup. A direct connection helps rule out problems caused by the hub.

### Connect Using Wi-Fi

1. Confirm that the printer and computer are within range of the wireless router.
2. Open the printer’s wireless or network settings.
3. Select the correct Wi-Fi network.
4. Enter the Wi-Fi password when prompted.
5. Wait for the printer to confirm that it is connected.
6. Confirm that the Windows computer is connected to the same network.
7. Keep the printer connected to the network while adding it in Windows.

**Note:** Some printers use a manufacturer application or temporary USB connection to complete the wireless setup. Follow the manufacturer’s official instructions for the specific model.

### Connect Using Ethernet

1. Confirm that the printer is turned on.
2. Connect one end of the Ethernet cable to the printer’s network port.
3. Connect the other end to an available router, network switch, or wall network port.
4. Wait for the network indicator on the printer or network port to become active.
5. Confirm that the Windows computer is connected to the same network.
6. Keep the printer connected to the network while adding it in Windows.

**Warning:** Connect a network printer only to a trusted network. Do not enter a private Wi-Fi password into an unfamiliar application or unofficial setup website.

## Add the Printer in Windows 11

This section explains how to locate and install the connected printer through Windows Settings.

After the printer is connected by USB, Wi-Fi, or Ethernet, add it to the list of printers available in Windows.

1. Select **Start**.
2. Select **Settings**.
3. Select **Bluetooth & devices**.
4. Select **Printers & scanners**.
5. Review the installed printers to confirm that the printer has not already been added.
6. Next to **Add a printer or scanner**, select **Add device**.
7. Wait while Windows searches for available printers.
8. Locate the correct printer in the search results.
9. Select **Add device** beside the printer.
10. Wait while Windows installs the printer and any available driver.
11. Confirm that the printer appears under **Printers & scanners**.

**Note:** The search may take several minutes. If the printer does not appear, confirm that it is turned on and connected, and then select **Add device** again.

If Windows still cannot find the printer, use the troubleshooting instructions under `### Windows Cannot Find the Printer` later in this guide.

## Set the Default Printer

This section explains how to choose the printer Windows uses automatically.

Set the newly connected printer as the default if you want Windows to select it automatically for print jobs.

1. Select **Start**.
2. Select **Settings**.
3. Select **Bluetooth & devices**.
4. Select **Printers & scanners**.
5. Turn off **Let Windows manage my default printer**.
6. Select the printer you want to use.
7. Select **Set as default**.
8. Confirm that **Default** appears beside the printer.

**Note:** If **Set as default** does not appear, confirm that **Let Windows manage my default printer** is turned off.

You can leave **Let Windows manage my default printer** turned on if you prefer Windows to use the printer selected most recently.

## Print a Test Page

This section confirms that Windows can communicate with the printer and send a print job successfully.

Print a Windows test page to verify the printer connection, driver, and basic printing functions.

1. Confirm that the printer is turned on and contains paper.
2. Select **Start**.
3. Select **Settings**.
4. Select **Bluetooth & devices**.
5. Select **Printers & scanners**.
6. Select the printer you added.
7. Select **Printer properties**.
8. On the **General** tab, select **Print Test Page**.
9. Wait for the printer to produce the test page.
10. Review the page for missing text, incorrect colors, streaks, or other print-quality problems.
11. Select **OK** to close the window.

**Note:** Some Windows versions may display **Print a test page** directly on the printer’s settings page instead of inside Printer properties.

The connection is working if the test page prints completely and does not display unexpected errors or major quality problems.

## Restart the Print Spooler

This section explains how to restart the Windows service that manages print jobs.

Restart the Print Spooler when print jobs remain stuck, the printer appears offline unexpectedly, or Windows stops sending jobs to the printer.

1. Save all open work.
2. Press `Windows + R` to open the **Run** window.
3. Enter `services.msc`.
4. Press `Enter`.
5. Locate **Print Spooler** in the list of services.
6. Right-click **Print Spooler**.
7. Select **Restart**.
8. Wait for the service to restart.
9. Confirm that the **Status** column shows **Running**.
10. Close the **Services** window.
11. Try printing again.

**Note:** Restarting the Print Spooler temporarily interrupts printing for all printers connected to the computer. It does not delete documents from the print queue.

If restarting the service does not release the stuck print jobs, continue to `## Clear a Stuck Print Queue`.

## Clear a Stuck Print Queue

This section explains how to cancel print jobs and clear the spool folder when restarting the Print Spooler is not enough.

Clear the print queue when documents remain stuck and prevent new print jobs from printing.

**Warning:** The manual procedure deletes pending print jobs. Save or record any documents that will need to be printed again.


1. Select **Start**.
2. Select **Settings**.
3. Select **Bluetooth & devices**.
4. Select **Printers & scanners**.
5. Select the affected printer.
6. Select **Open print queue**.
7. Right-click each print job and select **Cancel**.
8. Wait for the jobs to disappear from the queue.
9. If the jobs remain, press `Windows + R`.
10. Enter `services.msc`, and then press `Enter`.
11. Locate and right-click **Print Spooler**.
12. Select **Stop**.
13. Open **File Explorer**.
14. Enter `C:\Windows\System32\spool\PRINTERS` in the address bar, and then press `Enter`.
   **Warning:** Delete only the files inside the `C:\Windows\System32\spool\PRINTERS` folder. Do not delete the **PRINTERS** folder or files from another Windows folder.
15. Select and delete the files inside the **PRINTERS** folder.
16. Return to the **Services** window.
17. Right-click **Print Spooler**, and then select **Properties**.
18. Set **Startup type** to **Automatic**.
19. Select **Start**.
20. Select **Apply**, and then select **OK**.
21. Close the open windows.
22. Try printing again.

**Note:** Administrator permission may be required to stop the Print Spooler or delete files from the spool folder.

## Update the Printer Driver

This section explains how to install a current printer driver through Windows or the printer manufacturer.

Update the printer driver when the printer is not recognized, displays a driver error, loses features, or prints incorrectly.

### Update the Driver Through Windows

1. Select **Start**.
2. Select **Settings**.
3. Select **Bluetooth & devices**.
4. Select **Printers & scanners**.
5. Select the affected printer.
6. Select **Manage** if that option appears.
7. Select **Update driver**.
8. Follow the instructions displayed by Windows.
9. Restart the computer after the update finishes.
10. Try printing again.

**Note:** The **Manage** or **Update driver** option may not appear for every printer. If it is unavailable, check **Windows Update** or use the manufacturer’s official support website.

### Check for a Driver Through Windows Update

1. Select **Start**.
2. Select **Settings**.
3. Select **Windows Update**.
4. Select **Check for updates**.
5. Allow Windows to install available required updates.
6. Select **Advanced options**.
7. Under **Additional options**, select **Optional updates**.
8. Select **Driver updates** if the category appears.
9. Select the appropriate printer driver.
10. Select **Download & install**.
11. Restart the computer after the driver finishes installing.
12. Try printing again.

**Note:** If **Driver updates** does not appear, **Windows Update** does not currently have an optional printer driver available.

### Update the Driver Through the Manufacturer

1. Confirm the printer’s exact model number.
2. Confirm that the computer runs Windows 11.
3. Open a web browser.
4. Navigate directly to the printer manufacturer’s official support website.
5. Search for the exact printer model.
6. Locate the **Downloads**, **Drivers**, **Software**, or **Support** section.
7. Select a driver that supports Windows 11 and the computer’s processor type.
8. Download the newest compatible driver.
9. Open the downloaded installer.
10. Confirm that the developer or publisher matches the printer manufacturer.
11. Follow the manufacturer’s installation instructions.
12. Restart the computer if prompted.
13. Try printing again.

**Warning:** Download printer drivers only through Windows Update or the printer manufacturer’s official website. Do not use an unfamiliar third-party driver-download website.

## Verify the Printer

This section confirms that Windows recognizes the printer and can complete a print job after setup or troubleshooting.

Verify the printer connection, status, driver, and print quality before considering the setup or repair complete.

1. Confirm that the printer is turned on and does not display a hardware error.
2. Confirm that the printer contains paper and sufficient ink or toner.
3. Select **Start**.
4. Select **Settings**.
5. Select **Bluetooth & devices**.
6. Select **Printers & scanners**.
7. Confirm that the printer appears in the installed printer list.
8. Select the printer.
9. Confirm that the printer does not display **Offline**, **Driver is unavailable**, or another error status.
10. Confirm that the printer is set as the default if required.
11. Select **Printer properties**.
12. On the **General** tab, select **Print Test Page**.
13. Confirm that the test page prints completely.
14. Review the page for missing text, incorrect colors, streaks, or other quality problems.
15. Open the print queue and confirm that no completed or failed jobs remain stuck.
16. Print a small document from an application you normally use.
17. Confirm that the document prints from the correct printer.

**Note:** If **Print a test page** appears directly on the printer’s settings page, use that option instead of opening **Printer properties**.

The printer is ready for regular use when Windows recognizes it without an error, the print queue operates normally, and both the test page and a document print correctly.

## Troubleshooting

This section helps readers resolve common printer connection, driver, queue, and print-quality problems.

### Windows Cannot Find the Printer

Windows may not detect the printer if it is turned off, connected incorrectly, or unavailable on the network.

- Confirm that the printer is turned on and does not display a hardware error.
- Disconnect and reconnect the USB cable if using USB.
- Connect the printer directly to the computer instead of through a USB hub.
- Confirm that the printer and computer are connected to the same network if using Wi-Fi or Ethernet.
- Restart the printer and computer.
- Return to **Settings** → **Bluetooth & devices** → **Printers & scanners** and select **Add device** again.
- Select **Add a new device manually** if Windows offers that option and the automatic search continues to fail.
- Review the printer manufacturer’s official setup instructions.

### The Printer Shows as Offline

An offline status means Windows cannot currently communicate with the printer.

- Confirm that the printer is turned on.
- Check the USB, Wi-Fi, or Ethernet connection.
- Confirm that the printer and computer are connected to the same network.
- Restart the printer.
- Restart the computer.
- Restart the **Print Spooler** using the instructions earlier in the guide.
- Open the print queue and confirm that **Use Printer Offline** is not selected if that option appears.

### Print Jobs Are Stuck in the Queue

A failed or paused print job can prevent later documents from printing.

- Open the affected printer’s queue.
- Cancel the stuck print jobs.
- Restart the **Print Spooler**.
- Follow `## Clear a Stuck Print Queue` if the jobs do not disappear.
- Restart the printer and computer before trying again.

### The Print Spooler Service Is Not Running

Windows cannot process print jobs when the Print Spooler is stopped.

1. Press `Windows + R`.
2. Enter `services.msc`, and then press `Enter`.
3. Locate and right-click **Print Spooler**.
4. Select **Properties**.
5. Set **Startup type** to **Automatic**.
6. Select **Start**.
7. Select **Apply**, and then select **OK**.
8. Try printing again.

**Note:** Administrator permission may be required to change the Print Spooler settings.

### The Driver Is Unavailable or Incompatible

Windows may not have a working driver for the printer or the installed driver may not support Windows 11.

- Run **Windows Update** and check **Optional updates** for printer drivers.
- Follow `## Update the Printer Driver`.
- Confirm that the downloaded driver supports Windows 11.
- Confirm that the driver matches the exact printer model and processor type.
- Remove and reinstall the printer if the correct driver is installed but the error continues.
- Contact the printer manufacturer if no compatible Windows 11 driver is available.

### The Wrong Printer Receives the Print Job

Windows or the application may have selected a different printer.

- Review the printer selected in the application’s print window.
- Cancel the print job if it was sent to the wrong device.
- Follow `## Set the Default Printer`.
- Turn off **Let Windows manage my default printer** if Windows repeatedly changes the default printer.

### The Printer Produces Blank, Faded, Streaked, or Incorrect Pages

Poor print quality is usually caused by ink, toner, paper, print settings, clogged printheads, or a printer hardware issue rather than the Windows connection.

- Confirm that the correct paper type and size are loaded.
- Check the ink or toner levels.
- Confirm that protective tape was removed from newly installed cartridges.
- Run the printer’s cleaning, alignment, or maintenance process.
- Review the print-quality settings in the printer preferences.
- Update the printer driver and firmware.
- Follow the manufacturer’s official maintenance instructions.

**Warning:** Turn off and unplug the printer before removing jammed paper or accessing internal components unless the manufacturer’s instructions state otherwise. Avoid touching hot internal components in a laser printer.

## Next Steps

After connecting and verifying the printer, consider the following next steps:

- Save the printer manufacturer’s official support page.
- Record the printer model, connection type, driver version, and setup date.
- Enable automatic Windows updates to receive compatible printer and security updates.
- Keep the printer firmware current using the manufacturer’s official software.
- Configure scanning features if the printer includes a scanner.
- Review printing preferences for paper size, color, quality, and two-sided printing.
- Configure printer sharing if other authorized computers need to use a USB-connected printer.
- Keep replacement ink, toner, and paper available.
- Maintain regular printer cleaning according to the manufacturer’s instructions.
- Document any recurring errors and the steps that resolve them.

The printer is ready for regular use when Windows recognizes it, the correct printer is selected, the print queue functions normally, and documents print without errors.
