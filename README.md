<p align="center">
  <img src="assets/banner.png" alt="Xbox Wireless Adapter (Model 1713) Driver Fix for Windows 11" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-11%20x64-107c10?labelColor=2b3034" alt="For Windows 11 x64">
  <img src="https://img.shields.io/badge/adapter-Model%201713-107c10?labelColor=2b3034" alt="For adapter Model 1713">
  <img src="https://img.shields.io/badge/driver-21.50.45.656-107c10?labelColor=2b3034" alt="Driver version 21.50.45.656">
</p>

Windows 11 may not install a driver for the original Xbox Wireless Adapter. The adapter then shows up in Device Manager as **XBOX ACC** with a warning icon, and controllers can't connect to it. This guide fixes that by installing Microsoft's own signed driver by hand.

## Before you start

- **Check the model number.** It is printed on the adapter. This driver is only for **Model 1713**, the larger one shown here. The smaller Model 1790 needs a different driver.

  <img src="Screenshots/0.png" alt="Xbox Wireless Adapter for Windows, Model 1713, in its retail box" width="200">

- **Use a 64-bit Intel or AMD PC.** The driver does not support Windows on ARM.
- **Sign in with an administrator account.** Windows needs one to install drivers.

## Step 1: Get the driver

[**Download this repository as a ZIP**](https://github.com/Slade-Bennett/xbox-wireless-adapter-fix-1713/archive/refs/heads/main.zip), then right-click it and choose **Extract All**. The driver is in the `Driver` folder.

<details>
<summary><b>Or download the driver from Microsoft instead</b></summary>

<br>

The files are the same. This way you get them straight from the source.

1. Search the [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/Search.aspx?q=Xbox%20Wireless) for `Xbox Wireless`.

2. Find **Microsoft - Other hardware - Xbox Wireless Adapter for Windows**. Several entries share that name, so pick the one dated **12/7/2015** with a size of **212 KB**. Click **Download**, then click the `.cab` link.

   <img src="Screenshots/1.png" alt="The matching catalog entry and its .cab download link" width="700">

   You can also use the [direct download link](https://catalog.s.download.windowsupdate.com/d/msdownload/update/driver/drvs/2015/12/20810869_8ce2975a7fbaa06bcfb0d8762a6275a1cf7c1dd3.cab).

3. Right-click the `.cab` file and choose **Open**.

   <img src="Screenshots/2.png" alt="Opening the .cab file from the right-click menu" width="500">

4. Copy all four files into a new folder. Windows can't install the driver from inside the `.cab`.

   <img src="Screenshots/3.png" alt="The four driver files inside the .cab" width="700">

</details>

## Step 2: Install the driver

1. Plug in the adapter. Right-click the **Start** button and choose **Device Manager**.

   <img src="Screenshots/4.png" alt="Device Manager in the Start button's right-click menu" width="240">

2. Expand **Other devices** and find **XBOX ACC**.

   <img src="Screenshots/5.png" alt="XBOX ACC with a warning icon under Other devices" width="500">

3. Right-click **XBOX ACC** and choose **Update driver**.

   <img src="Screenshots/6.png" alt="Update driver in the right-click menu" width="600">

4. Choose **Browse my computer for drivers**.

   <img src="Screenshots/7.png" alt="Browse my computer for drivers" width="600">

5. Choose **Let me pick from a list of available drivers on my computer**.

   <img src="Screenshots/8.png" alt="Let me pick from a list of available drivers on my computer" width="600">

6. Leave **Show All Devices** selected and click **Next**.

   <img src="Screenshots/9.png" alt="Show All Devices selected in the device type list" width="600">

7. Click **Have Disk**.

   <img src="Screenshots/10.png" alt="The Have Disk button" width="600">

8. Click **Browse**.

   <img src="Screenshots/11.png" alt="The Browse button in Install From Disk" width="600">

9. Go to the folder with the driver files, select **mt7612us.inf** and click **Open**.

   <img src="Screenshots/12.png" alt="Selecting mt7612us.inf" width="600">

10. Click **OK**.

    <img src="Screenshots/13.png" alt="Confirming the folder in Install From Disk" width="600">

11. Check that **Xbox Wireless Adapter for Windows** is listed with **This driver is digitally signed** below it, then click **Next**.

    <img src="Screenshots/14.png" alt="Xbox Wireless Adapter for Windows, shown as digitally signed" width="600">

12. When you see **Windows has successfully updated your drivers**, click **Close**.

    <img src="Screenshots/15.png" alt="Windows has successfully updated your drivers" width="600">

## Step 3: Check that it works

In Device Manager, expand **Network adapters**. **Xbox Wireless Adapter for Windows** should be listed there without a warning icon.

<img src="Screenshots/16.png" alt="Xbox Wireless Adapter for Windows under Network adapters" width="600">

To connect a controller, turn it on and press the button on the adapter. Then hold the controller's **Pair** button until the Xbox button flashes quickly. It stays lit once connected.

## Troubleshooting

| Problem | What to try |
|---|---|
| **XBOX ACC** isn't listed | Plug the adapter into a different USB port. If it is already under **Network adapters**, the driver is installed |
| The driver isn't found, or the install fails | Make sure the ZIP or `.cab` was extracted and all four files are in the same folder |
| **Xbox Wireless Adapter for Windows** isn't offered in step 11 | Check the model number. This driver only matches Model 1713 |
| It is installed, but controllers won't connect | Unplug the adapter, plug it back in and pair the controller again |

> [!WARNING]
> If Windows says the driver is **not signed** or can't verify its publisher, cancel the install. These files carry Microsoft's signature, so that message means they were changed or damaged. Download them again.

## Removing the driver

In Device Manager, right-click **Xbox Wireless Adapter for Windows** and choose **Uninstall device**. Tick the box to remove the driver as well, then click **Uninstall**.

## About the driver files

| File | What it is |
|---|---|
| `mt7612us.inf` | Setup information, and the file you select during the install |
| `mt7612us.sys` | The driver |
| `mt7612us.cat` | Microsoft's signature for the other files |
| `FW_ACC_00U.bin` | Firmware for the adapter |

This is Microsoft's driver version 21.50.45.656, dated December 8, 2015, and the files are unmodified. It matches hardware ID `USB\VID_045E&PID_02E6`.

The driver belongs to Microsoft and is included here for convenience. This project is not affiliated with or endorsed by Microsoft or Xbox.
