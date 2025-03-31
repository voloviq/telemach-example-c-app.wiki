# **Telemach Example C App Wiki**

## **Overview**
This repository contains a collection of simple example applications designed for STM32MP15x A7 core. These examples aim to demonstrate how to create applications, transfer them to an embedded device, and debug them effectively.

---

## **Getting Started**
### **Prerequisites**
Before using this repository, make sure you have the following tools installed:

1. **Compiler**: [STM32MP1 GCC](https://sysprogs.com/getfile/2191/stm32mp1-gcc12.3.0.exe)  
   * Install acquired toolchain in proposed default localisation
   * Add to your Windows environment PATH:  
     `C:\SysGCC\stm32mp1\i686-w64-mingw32\usr\bin\arm-ostl-linux-gnueabi\`

2. **Visual Studio Code**: [Download here](https://code.visualstudio.com/docs/?dv=win64user)  
   Install the following VS Code extensions:  
   - C/C++  
   - Makefile Tools  
   - Better Status Bar

### **Opening Projects**
1. Open Visual Studio Code.
2. Navigate to `File -> Open Folder -> Select the desired example folder (e.g., hello-world)`.  
   *Note: Do not enter inside the folder itself!*

---

## **Examples**
### **1. Hello World**
A basic "Hello World" example to get you started with STM32MP15x development.

### **2. Show Current Time**
An example demonstrating how to retrieve and display the current system time.

---

## **Debugging**
Debugging is possible directly in Visual Studio Code by pressing the **F5** key.

---

## **Goals of These Examples**
The primary objectives are:
- To simplify the development of applications for STM32MP15x.
- To teach users how to transfer applications to embedded devices.
- To enable effective debugging processes.
