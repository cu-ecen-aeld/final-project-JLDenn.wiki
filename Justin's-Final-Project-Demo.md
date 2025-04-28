# Overview

My (Justin's) final project is a toolbox inventory system that consists of a low power Bluetooth LE QR code scanner mounted on a toolbox along with a central device built from a Raspberry Pi 4B running a buildroot image that connects to the BLE scanner and provides a web interface for tool inventory control and status updates. 

Since I did this project as an individual and had no teammates. I was responsible for all aspects of this project, Including the buildroot Raspberry Pi image and the QR code toolbox mounted scanner firmware (developed for one of my other classes)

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
* Getting a buildroot image to run on the raspberry pi took some effort. Trying to fit the examples online into the build.sh process we used during the class assignments took a bit of time, but I finally got the build.sh scripts updated to do what I needed them to do for raspberry pi builds. 
* Learning how bluetoothctl and gatttool CLI applications worked so I could properly connect to and control a BLE server required quite a bit of experimentation and research.
* I used Expect scripts to interact with the CLI versions of bluetoothctl and gatttool since they don't support all of their functions in pure command line calls. I hadn't ever used expect scripts before (nor did I now they existed), so learning the syntax and available capabilities for that language took some time as well.
* CGI scripts were also a challenge to use since I've never used that form of web programming before. But to maintain a more simple image for the Pi, I wanted to learn how to create simple server side processing for web requests via cgi scripting. This took some time to figure out how to pass data from the page request to the script and back again.
* I attempted to create a binary written in c to perform the Bluetooth actions (connect, pair and transfer data), but I ran into issues trying to find documentation or example code for how to integrate a custom application with the bluez source. I believe I could still get it done, but I ran out of time and never got past the ability to perform a scan for BLE devices and printing the results to the screen.

# Lessons Learned
* I'm very grateful to have learned how to create a fully functional Linux build for an embedded system. I've been wanting to learn that "simple" process for some time now.
* Using cgi scripts to process server-side actions was another thing I have really wanted to look into, and now I at least have a basic understanding of how it works.
* Bluetooth control via Linux was another new knowledge nugget that I'm grateful to know now
