# USB Device Activity Monitor

## Overview

USB Device Activity Monitor is a small desktop program for Windows. It keeps an eye on the USB ports of a computer and notices when a device is plugged in or unplugged. USB is the common type of port used for things like flash drives, keyboards, mice and webcams.

The program shows a list of the devices that are currently connected, along with details such as the device name, manufacturer, serial number and, for storage devices, the size. It also keeps a record of what happens, both in a log on the screen and in a log file called usb_log.txt.

The program was written in Java and uses Swing, which is the part of Java used to build windows, buttons and lists. It was first made under the name USB Sentinel, and that name still appears as the title of the program window.

This was a 2nd-year university group project, completed in 2025.

## Problem Statement

When a USB device is plugged into or removed from a computer, there is usually no simple record of what happened or when it happened. Being able to see which devices were connected to a machine, and when, can be useful. This project tries to help with that by watching USB connections and disconnections and writing them down with the date and time.

## Objectives

- Find the USB devices that are connected to the computer and show their details.
- Notice when a device is plugged in or unplugged while the program is running.
- Show what happens in a log on the screen as it happens.
- Save the activity to a log file with the date and time.
- Let the user write down a device insertion or removal by hand.
- Pick out input devices such as keyboards and mice.

## Features

These are the features that are actually in the code.

- **A window with buttons and lists.** It has a Manual Device Entry section, a Connected USB Devices drop-down list, a dark Activity Log area and a set of buttons.
- **Finding devices with usb4java and libusb.** usb4java is a Java library that talks to USB devices through a lower-level library called libusb. The program uses it to list every connected USB device and read its vendor and product ID (a pair of codes that identify the maker and the model), manufacturer, product name and serial number. It also works out the type of device from a code the device reports, such as HID (the standard type for keyboards and mice), mass storage, USB hub, printer, video device or a general USB device.
- **Finding USB storage devices with WMI.** WMI stands for Windows Management Instrumentation. It is a built-in Windows feature that gives information about the computer and its hardware. The program runs the Windows wmic command to list USB disk drives, with their model, serial number and size in GB.
- **One combined list.** The results from both ways of scanning are put together into one list. The program scans again every 3 seconds in the background.
- **Noticing connections and disconnections.** Each scan is compared with the one before it. A device that is new is reported as connected, and a device that is gone is reported as disconnected. The device list and the log on the screen then update by themselves.
- **A live activity log** in the window. If the device looks like an input device, an extra line is added to say so.
- **Saving to a log file.** Entries are added to the end of usb_log.txt, in the folder the program was started from. Each line looks like this:

  ```
  [yyyy-MM-dd HH:mm:ss] USB Inserted - Device: ..., Manufacturer: ..., ID: ..., Type: ..., Serial: ..., Capacity: ...
  ```

- **Manual device entry.** The user types a device name and manufacturer, then clicks Log Manual Insertion or Log Manual Removal. The entry is saved to the log file and shown in the log on the screen. If the device name is empty, a warning pops up.
- **Auto Monitoring on and off.** The Start Auto Monitoring button, which turns into Stop Auto Monitoring once it is on, decides whether connections and disconnections that the program detects are also saved to the log file. It is off when the program starts.
- **Finding input devices.** A device is treated as an input device if its type is HID, human interface or input, or if its name includes a word like keyboard, mouse, controller, gamepad, joystick, touchpad, webcam, camera or microphone. The Detect Input Devices button lists these devices in the log, and the Show Only Input Devices tick box hides everything else in the drop-down list.
- **Test Detection.** This lists the devices that are currently found, with a count, in the activity log.
- **Refresh Devices.** This updates the drop-down list when the user wants.
- **Closing cleanly.** When the window is closed, the background scanning is stopped and libusb is shut down properly.

## Technologies

- **Java**, the programming language, including:
  - Java Swing and AWT, which are used to build the window, buttons and lists
  - the Java file writing tools, used to save the log file
  - the Java date and time tools, used for the timestamps
  - Java tools for sharing data safely between parts of the program that run at the same time
- **usb4java 1.3.0** (MIT licence), together with the **libusb4java 1.3.0** native library for 64-bit Windows. These let Java talk to USB devices.
- **Apache Commons Lang 3.8.1** (Apache License 2.0), a supporting library that usb4java uses behind the scenes.
- **WMI**, used through the Windows wmic command, to find USB disk drives.

## Project Structure

```
usb-device-activity-monitor/
├── UsbMonitorGUI.java      All the source code (several classes in one file)
├── lib/
│   ├── usb4java-1.3.0.jar
│   ├── libusb4java-1.3.0-win32-x86-64.jar
│   └── commons-lang3-3.8.1.jar
├── docs/
│   └── screenshots/        Screenshots for this README (to be added)
├── README.md
└── .gitignore
```

A class is a piece of code that groups related data and actions together. All the classes are inside UsbMonitorGUI.java:

| Class | What it does |
|---|---|
| MyDevice | Stores the details of a device that will be logged: name, manufacturer, device ID, device type, serial number and storage size. It can also turn those details into one line of text. |
| LogEntry | Represents one logged event. It holds a MyDevice, an action (Inserted or Removed) and the time it happened, and it builds the line that goes into the log. |
| Logger | Adds log entries to the end of the log file. |
| WmiUsbScanner | Runs wmic to find USB disk drives and turns the result into device records. |
| UsbScanner | Lists USB devices using libusb, reads their details and works out the device type. |
| USBMonitor | The main controller. It starts libusb, runs the scan every 3 seconds, combines the two scans, notices connections and disconnections, tells the window about them and cleans up when the program closes. It also contains the main method, which is where the program starts. |
| USBMonitor.USBEventListener | A small interface that lets the window be told when a device is connected or disconnected. |
| USBMonitor.DeviceInfo | Holds the details of a device found by a scan. It can be turned into a MyDevice for logging, it checks whether a device is an input device, and it prepares the text shown in the list and the log. |
| UsbMonitorGUI | The program window, with its sections, buttons and the log on the screen. It handles manual logging, logging of detected events, and refreshing and filtering the device list. |

## Requirements

- **A 64-bit Windows computer.** The program only works on Windows because it uses the wmic command, and the included native library is for 64-bit Windows. Microsoft has marked wmic as outdated, and it may not be installed on newer versions of Windows 11.
- **Java Development Kit (JDK) 8 or newer.** The JDK is the set of tools needed to compile and run Java programs. The project was built on 64-bit Windows with JDK 25, and it also compiles for Java 8.
- **The three library files in the lib folder.** These are already included in this repository, so nothing extra needs to be downloaded.

## Setup

1. Install a JDK, version 8 or newer. To check that it is installed, open Command Prompt and type javac -version. If a version number appears, it is ready.
2. Download the project from this GitHub page. Click the green Code button, choose Download ZIP, and then unzip the file.
3. Open Command Prompt in the project folder, which is the folder that contains UsbMonitorGUI.java and the lib folder. One way to do this is to open the folder in File Explorer, type cmd in the address bar and press Enter.

## How to Run

First, compile the code. Compiling turns the Java source code into a form the computer can run. Type this command and press Enter:

```
javac -cp "lib\*" -d out UsbMonitorGUI.java
```

This uses the libraries in the lib folder and puts the compiled files into a new folder called out.

Then start the program:

```
java -cp "out;lib\*" USBMonitor
```

The program starts from the USBMonitor class, which is why the command says USBMonitor and not UsbMonitorGUI. After a moment the program window should open.

The log file usb_log.txt is created in the folder you ran the command from.

## Screenshots

Screenshots are coming soon.

## My Contribution

This was a group project. My role was Data and Logging Specialist. I worked on the parts that store device details and write the log:

- **MyDevice**, the device class that stores the details of a device to be logged.
- **LogEntry**, which combines a device with an action and a timestamp and builds the log line.
- **Logger**, which adds log entries to the log file.

## Known Limitations

These are things the program does not handle perfectly yet.

- **Some devices can appear twice.** Devices found through WMI and devices found through libusb are stored under different names, and the code that could match them up is not used. Because of this, the same USB storage device can show up twice in the list.
- **Devices already plugged in at startup are not logged.** Devices that are connected when the program starts are used as the starting point. They appear in the device list, but they are not logged as connected.
- **Detected events are only saved to the file while Auto Monitoring is on.** When it is off, they only appear in the log on the screen.
- **Clear Log only clears the screen.** It empties the log on the screen but does not change usb_log.txt.
- **Some unused code.** The extractVidPid method and the logEntries list are in the code but are never used.
- **Wrong wording on disconnection.** When an input device is unplugged, the extra log line says Input device detected instead of saying it was disconnected.
- **Windows only.** Detection depends on wmic and on the 64-bit Windows native library.
- **Checks every 3 seconds.** The program looks for changes every 3 seconds. A device that is plugged in and removed within those 3 seconds may be missed, and events can show up a few seconds late.
- **Storage size is shown in whole GB.** The size is rounded down, so for example a 15.9 GB drive shows as 15 GB.
- **Two identical devices can look like one.** Devices found through libusb are identified only by their vendor and product ID, so two devices of the same model can be shown as a single device.

## Future Improvements

These are only ideas for the future. None of them have been built yet.

- Match the WMI and libusb results for the same device so that each device appears only once.
- Log the devices that are already connected when the program starts.
- Make Clear Log also clear the log file, or add a separate option for that.
- Fix the disconnection message for input devices.
- Add support for macOS and Linux by replacing the wmic scan and including the native libraries for those systems.
- Let Windows tell the program when a device changes, instead of checking every 3 seconds.
- Add an option to export or filter the log.
- Split the single source file into separate files, one for each class.

## Licence

No licence is granted for this project. All rights reserved. This means others may look at the code, but they are not given permission to reuse it.

The included third-party libraries keep their own licences: usb4java (MIT) and Apache Commons Lang (Apache License 2.0).
