# Overview

My (Justin's) final project is a toolbox inventory system that has a low power Bluetooth LE QR code scanner mounted on a toolbox along with a central device built from a Raspberry Pi 4B running a buildroot image that connects to the BLE scanner and provide a web interface for tool inventory control and status updates. 

# Video Outline

The video demonstrates: 
* Connecting to the Pi's uhttp web server
* Files and startup scripts built for the project
* Entry of MAC address and connection to QR tool scanner
* Example of tool being scanned in/out of the toolbox
* Adding a new tool to the database
* Removing an existing tool from the database
* Updating a tool name
* Automatic reconnection following power cycle of either device
* Showing the bt.conf file that defines the scanner's MAC address
* Scan-less request for toolbox inventory state
* Describe the datactrl binary application's function

See video below...
[![image](https://github.com/user-attachments/assets/ec106e96-9d99-4134-8a06-5ab551e8504d)](https://hijaxdesigns.com/static/inventory_demo_aeld_web.mp4)

# Challenges

# Lessons Learned