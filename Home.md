# Student Video Demo
[Demo Video Page](https://github.com/cu-ecen-aeld/final-project-JLDenn/wiki/Justin's-Final-Project-Demo)

# Project Overview
For this project I built a toolbox inventory system controller device using buildroot on a Raspberry Pi4. I built a Bluetooth LE QR code scanner in my IoTEF (ECEN 5823) class that will act as a toolbox mounted QR scanner to scan in/out tools with QR codes on them as they are replaced/removed from a toolbox. I see this system possibly being used in an aircraft maintenance hanger or auto mechanic shop where tool control is very important. 

I made the BLE central unit with a buildroot image running on the Pi4, where my application makes use of the Bluez project to pair the BLE QR code scanner and the Pi, which acts as a local database that maintains the toolbox inventory internally and provides a user interface web page to add/update/remove tools from the toolbox's inventory. The eventual final concept would allow one Pi to connect to all of the toolboxes in a garage and maintain all of their inventories, and provide a central point to query for missing tools for all toolboxes.

## The controller (Raspberry Pi4):
* Initially connects and pairs with the BLE scanner (this requires user interaction during initial bring-up with fresh firmware)
* It provides a way for users to add/update/remove tools in the database via web interface. Entries contain the tool QR code, the toolbox ID it will be kept in, a tool name, and the current checked in/out state.
* Every time the scanner sends a check-in/out indication, the database is updated and the Pi responds with the latest number of tools currently removed from that toolbox so the scanner can display the outstanding tool count on its display.
* There is a way for the scanner to request an "end of day" report with the number of tools are checked out of that toolbox and includes the name of one of those tools to aid in locating it.
* The pi also provides a summary web page that shows all tools signed out of any toolbox. 

<img src="https://github.com/user-attachments/assets/eb21622b-d456-4980-a6f6-0543337d89b3" width="400">


## The BLE scanner (Developed on the Blue Gecko dev board):
* Sleeps until one of two buttons are pressed. 
* On button press, the scanner wakes up and accept either a CHECK-IN or CHECK-OUT scan (depending on the button)
* For ~5 seconds wait for a QR code scan using the QR Scanner I integrated (https://www.sparkfun.com/useful-sensors-tiny-code-reader.html)
* On scan, it reads the code and send an indication to the central (my Pi) with the toolbox ID, IN or OUT, and the tool code.
* It displays the feedback from the central with the total number of tools currently checked out of the toolbox.
* It waits for another ~5 seconds for another tool scan
* Then finally returns to sleep.

<img src="https://github.com/user-attachments/assets/7243d48b-0d71-4bd1-b52a-8913ca978512" width="400">

## System Block Diagram
![Tool Inventory Ctrl Dia](https://github.com/user-attachments/assets/0643f3b8-dd09-44f5-b09b-717819999939)

The management computer connects to the Pi over Ethernet using a web interface hosted by the uhttp server providing the inventory control interface to allow for adding/removing/editing tool information. 

## Software Flow Diagram
![Pi SW flow chart](https://github.com/user-attachments/assets/ded876c9-dfec-442f-a4d9-fdb261832543)



# Target Build System
I used Buildroot to develop a firmware image for a Raspberry Pi4.

# Hardware Platform
This project was developed and tested on a Raspberry Pi 4B, and makes use of the integrated Bluetooth radio and Ethernet connection to perform all specified functions. 

# Open Source Projects Use
* I used the [Bluez Protocol Stack](https://www.bluez.org/) to help with the Raspberry Pi BLE interface to the scanner
* I used the uhttp web service as my web interface.
* I also used a CSV library to read in CSV file data holding the tool information (https://github.com/rgamble/libcsv)

# Previous Content
* I made use of assignment 5's Buildroot setup as a starting point to build my image. 

This project did not directly include any other previous team's AESD project content, and was started from essentially ground zero on that front.

# New Content
* This project required the development of a simple database type storage system that allowed state and content updates and searches so it can properly manage the inventory of the toolboxes. 
* It also required a web server to provide a user interface for tool management.
* I needed to develop Bluetooth connect and pair logic

# Shared Material
I connected my Pi4 to a Blue Gecko dev board where the QR Code tool scanner was developed. This development effort was completed for my final project in my IoTEF class (ECEN5823)

# Project Team:
Justin Denning is the sole member of this development team.


# Project Source Repos:
- The buildroot repo: [Assignment 5 Repo](https://github.com/cu-ecen-aeld/assignment-5-JLDenn)
- The implementation code repo: [This Repo](https://github.com/cu-ecen-aeld/final-project-JLDenn)

# Project Schedule:
[Project Schedule Table](https://github.com/users/JLDenn/projects/1/views/1?groupedBy%5BcolumnId%5D=186386649)

# Readme
[Readme for the project](https://github.com/cu-ecen-aeld/final-project-JLDenn/blob/main/readme.md)

