# Demo Video
[![image](https://github.com/user-attachments/assets/ec106e96-9d99-4134-8a06-5ab551e8504d)](https://hijaxdesigns.com/static/inventory_demo_web.mp4)

# Project Overview
I will be making a toolbox inventory system controller device using buildroot on a Raspberry Pi4. I'm building a Bluetooth LE QR code scanner in my IoTEF (ECEN 5823) class that will act as a toolbox mounted QR scanner to scan in/out tools with QR codes on them as they are replaced/removed from a toolbox. I see this system possibly being used in an aircraft maintenance hanger or auto mechanic shop where tool control is very important. 

I plan to make the BLE central unit with a buildroot image running on the Pi4, where my application will make use of the Bluez project to pair the BLE QR code scanner and the Pi, which will act as a local database that maintains the toolbox inventory internally and provides a user interface (likely a basic web page) to add/update/remove tools from the toolboxes. The eventual final concept being one Pi could connect to all of the toolboxes and maintain all of their inventories, and provide a central point to query for missing tools for all toolboxes.

The controller (Raspberry Pi4) will:
* Initially connect and pair with the BLE scanner (this will require user interaction during initial bring-up with fresh firmware)
* It will provide a way for users to add/update/remove tools in the database (likely web interface). Entries will contain the tool QR code, the toolbox ID it will be kept in, a tool name, and the current checked in/out state.
* Every time the scanner sends a check-in/out indication, the database will be updated and the Pi will respond with the latest number of tools currently removed from that toolbox so the scanner can display the outstanding tool count on its display.
* There will be a way for the scanner to request an "end of day" report with the number of tools are checked out of that toolbox and would include the name of one of those tools to aid in locating it.
* The pi will also provide a summary web page that shows all tools signed out of any toolbox. 

<img src="https://github.com/user-attachments/assets/eb21622b-d456-4980-a6f6-0543337d89b3" width="400">


The BLE scanner (Developed on the Blue Gecko dev board) will:
* Sleep until one of two buttons are pressed. 
* On button press, the scanner will wake up and accept either a CHECK-IN or CHECK-OUT scan (depending on the button)
* For ~5 seconds wait for a QR code scan using the QR Scanner I'm getting (https://www.sparkfun.com/useful-sensors-tiny-code-reader.html)
* On scan, it will read the code and send an indication to the central (my Pi) with the toolbox ID, IN or OUT, and the tool code.
* Display the feedback from the central with the total number of tools currently checked out of the toolbox.
* Wait for another ~5 seconds for another tool scan
* Return to sleep.

<img src="https://github.com/user-attachments/assets/7243d48b-0d71-4bd1-b52a-8913ca978512" width="400">

## System Block Diagram
![Tool Inventory Ctrl Dia](https://github.com/user-attachments/assets/0643f3b8-dd09-44f5-b09b-717819999939)

Edit: (I removed the early development telnet connection plan because I got the uhttp server working already)
The management computer will connect to the Pi over Ethernet using a web interface hosted by the uhttp server to provide the inventory control interface to allow for adding/removing/editing tool information. 

# Target Build System
I will be using Buildroot to develop a firmware image for a Raspberry Pi4.

# Hardware Platform
This project will be developed and tested on a Raspberry Pi 4B, and will make use of the integrated Bluetooth radio and Ethernet connection to perform all specified functions. 

# Open Source Projects Use
* I plan to use the [Bluez Protocol Stack](https://www.bluez.org/) to help with the Raspberry Pi BLE interface to the scanner
* I plan to use uhttp web service as my web interface.

# Previous Content
* I will possibly be using the code I developed for assignment 6 (the aesdsocket application) to provide remote management of the tool inventories.
* I will also make use of assignment 5's Buildroot configurations to build my image. 
* I will also use a CSV library to read in CSV file data holding the tool information (https://github.com/rgamble/libcsv)

This project will not directly include any other previous team's AESD project content, and will be started from essentially ground zero on that front.

# New Content
* This project will require the development of a simple database type storage system that will allow state and content updates and searches so I can properly manage the inventory of the toolboxes. 
* It will also require a web server to provide a user interface for tool management.
* I will need to develop Bluetooth connect and pair logic

# Shared Material
I will be connecting my Pi4 to a Blue Gecko dev board where the QR Code tool scanner will be developed. This development effort is ongoing for my final project in my IoTEF class (ECEN5823)

# Project Team:
Justin Denning is the sole member of this development team.


# Project Source Repos:
- The buildroot repo: [Assignment 5 Repo](https://github.com/cu-ecen-aeld/assignment-5-JLDenn)
- The implementation code repo: [this repo](https://github.com/cu-ecen-aeld/final-project-JLDenn)

# Project Schedule:
[Project Schedule Wiki](https://github.com/cu-ecen-aeld/final-project-JLDenn/wiki/Project-Schedule)

# Readme
[Readme for the project](https://github.com/cu-ecen-aeld/final-project-JLDenn/blob/main/readme.md)

# Blockers
<del>Development on the Blue Gecko is currently on hold until I receive the I2C QR Code Scanners in the mail, which are due by 9 April.
Edit: I received the I2C QR code scanner, and fully integrated it into the Blue Gecko. I got the BLE scanner fully working and am now working on smoothing out the integration with the buildroot build on the Pi. </del>
