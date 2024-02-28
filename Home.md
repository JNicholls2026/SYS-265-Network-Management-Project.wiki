# Paessler Router Traffic Grapher Network Management

### We used the Paessler Router Traffic Grapher (PRTG) Network Monitor Version 5.7.2. We received our initial information from:

https://en.wikipedia.org/wiki/Paessler_PRTG

**Some Pros of PRTG include:**
   * Easy Install and Config

   * Specific server metrics

   * Structure of device hierarchy. 

**Some Cons PRTG include:**
   * Difficult initial setup

   * Only being Windows-based

   * Difficulty monitoring Linux/Unix systems.

## Build and Config Instructions:

### Step One

Download the software on a Windows-based system from a browser, we decided on mgmt01: (Link to Download From)

https://www.paessler.com/prtg/download

### Step Two:

Once installed go to the download folder, and run the .exe file (The Installer):

![image](https://github.com/JNicholls2026/SYS-265-Network-Management-Project/assets/114191684/cccfe9c8-6790-4da3-b67d-20320d2b3037)

**Note:** You will need an email address to configure for alerts:

![image](https://github.com/JNicholls2026/SYS-265-Network-Management-Project/assets/114191684/9dd61447-2c7b-4ed5-9f05-62e74cbde775)

### Step Three:

Run the installer with express settings: (Will simplify the installation)

![image](https://github.com/JNicholls2026/SYS-265-Network-Management-Project/assets/114191684/1742836f-bc15-4fbe-ad20-64df9ba19871)

### Step Four:

Follow Through all the steps in the Install wizard to fit your needs, it will lead you to the install screen:

![image](https://github.com/JNicholls2026/SYS-265-Network-Management-Project/assets/114191684/e92d1f81-9007-49b2-8d33-3afec53758a5)

### Step Five: 

To configure, browse to your local IP Address: (Will always be 127.0.0.1 if you’re on your home box)

![image](https://github.com/JNicholls2026/SYS-265-Network-Management-Project/assets/114191684/923fb874-1db9-42ce-a27d-e005bd71bc77)

### Step Six: 

**Decide what boxes you will be monitoring**

We decided on:

   * web01(Linux Box)
   * ad01(Windows Box))

### Step Seven: 

To set up the devices, select devices in the top left then click add device, you will need to select the 10.0.5 subnet

**ad01:**

![image](https://github.com/JNicholls2026/SYS-265-Network-Management-Project/assets/114191684/d64df08b-6c98-457d-8e43-96f0064d330a)

**Web01:**

![image](https://github.com/JNicholls2026/SYS-265-Network-Management-Project/assets/114191684/67340276-366b-43c3-aac2-e6260ce3ba98)

**Upon creation of the devices you will need to wait for the system check to finish.**

### Step Eight: 

Make sure to install the SNMP Feature on both ad01 and mgmt01 by selecting add roles and features and add SNMP Service on both boxes:

![image](https://github.com/JNicholls2026/SYS-265-Network-Management-Project/assets/114191684/593ee44b-f43b-4d0d-b59d-237654e1c0cc)

(This caused us a lot of issues but when we took our time, it got a lot simpler so; take your time)

### Step Nine:

Make sure community strings are properly configured in both the sensor and the OS

![image](https://github.com/JNicholls2026/SYS-265-Network-Management-Project/assets/114191684/222b09f8-8b98-4871-8a4d-f69487b98568)

## Pros and Cons

### Pros:

   * Easy installation

   * Excellent user interface and dashboard

   * Easy and specific server metrics 

   * Good structure in terms of device hierarchy

   * Partially free, partially paid

### Cons:

   * Complex sensor setup

   * Problems creating access for other users

   * Issues when trying to monitor Linux-based systems

   * Issues with configuring

### Do we recommend PRTG?

**Yes**

**We recommend PRTG** for a couple of reasons. It’s **easy to install** because it is a web-based installation. It has a **great user interface** and sensor dashboard, making it easy to view those alerts in case anything goes wrong. **Good sensor selection**, allowing for a variety of different alerts to be set up. **Great overall monitoring software**, more tailored towards Windows rather than Linux. May run into **issues with setting up sensors for Linux-based systems**, but for Windows, it is a really good, **straightforward monitoring software**.



PRTG Demonstration Video: https://youtu.be/E7vEQOhN5uI

