# Custom-Desktop-Computer-Build
A custom PC build for a one person, online, small business.

## Project Overview (Goals)
• Requester asked me to build a desktop computer that be can used for a small business. This computer would need to be able to run multiple applications at the same time, Adobe Photoshop, and be able to handle large photoshop files. They already had monitors, a mouse, and keyboard; therefore, the tower itself needed to be planned, assembled, and functionality verified.

## Parts List
1. Gigabyte X870 Aorus Elite WiFi 7 ATX Motherboard
2. AMD Ryzen 9 9950x Granite Ridge AM5 4.30GHz 16-Core Boxed Processor
3. Klevv FIT V 32GB (2 x 16GB) DDR5-6000 PC5-48000 CL30 Dual Channel Desktop Memory Kit - Jet Black
4. Gigabyte NVIDIA GeForce RTX 5070Ti WINDFORCE SFF Overclocked Triple Fan 16GB GDDR7 PCIe 5.0 Graphics Card
5. Samsung 9100 PRO 2TB Samsung V NAND TLC NAND (V8) PCIe Gen 5 x4 NVMe M.2 Internal SSD
6. Corsair NAUTILUS 360 RS ARGB 360mm AIO Liquid CPU Cooling Kit - Black
7. Lian Li EDGE GOLD 1000 Watt 80 Plus Gold ATX Fully Modular Power Supply (Black) - ATX 3.1 Compatible

## Component Selection

## Design Decisions
• Requester specifically asked for RGB fans for a green color.

## Assembly

## Software Setup
This part took me the longest due to having issues with internet section of the Windows 11 setup. The motherboard did not have a wifi driver and I was unsure how to get passed this section so I googled for suggestions. I ended up bypassing this wifi setup using the command prompt and the command oobe\bypassnro. This reset the computer and then allowed me to continue without setting up the wifi.<br/>
</br>
I needed to go to the motherboard's manufacturer website and download the correct driver to a usb drive. The box of the motherboard was not specific as to which driver--either Realtek or Mediatek--this motherboard used so I decided to download both to test which one was the correct driver. This allowed me to download a zip file containing the application for the driver. I then had to download a third party application to access that driver from the application from the zip file.

## Troubleshooting
Problem 1 - WIFI setup within Windows configuration
  What happened:
  As I was setting up Windows I wasn't able to configure the WIFI because the computer lacked the WIFI driver and I was nowhere near an ethernet port to bypass this issue.

  What I researched:
  On a separate computer, I utilized the Internet and found there was a way to bypass the WIFI setup portion of the Windows configuration using the command prompt and the command oobe/bypassnro.
  I searched for more information on this motherboard on why I could not setup the WIFI during Windows configuration and it was due to WIFI 7 being relatively new that sometimes Windows installation does not have a driver for them yet (FIX THIS). I then searched for the manufacturer--Gigabyte--and located their support page which included a list of different types of drivers. I used the box the motherboard came in to identify the revision of the motherboard I had to verify I was on the correct version of the support page. There were two types of WIFI drivers for this--RealTek and MediaTek--and the box was not specific to which driver this motherboard required. (talk about needed third-party app 7-zip to extract the driver files out of the .exe file from the motherboard manufacturer website)

  Solution:
  I downloaded the driver and extracted it within an empty flashdrive and used third-party application 7-zip to extract the files from the .exe application. I then moved the flashdrive to the new computer and installed the driver and setup the WIFI on the new computer.

  What I learned:
  I am disappointed in how long it took me to fix this issue. I am familiar with needing to update drivers, but this was the first time I have had to troubleshoot drivers, especially within the setup of Windows. Next time I have this issue, I will know what to look for. (FIX THIS.)


Problem 2 - Need to install other drivers
  What happened:
  (This issue intertwines with Problem 1) After I setup Windows and created a user profile, I found out that the GPU wasn't working through checking the task manager. I also didn't hear nor see the fans moving. Initially, I reseated the GPU to verify that it was installed properly, but I still had the same issue.
  
  Solution:
  After having fixed Problem 1, I could download every driver that Microsoft recommended for the new desktop computer, which included the GPU driver. After downloading the driver, I went back into task manager and verified the GPU was working properly.

  

## Overall Project Lessons Learned
This project gave me practical experience with:
- PC hardware installation and component identification
- Windows installation and configuration
- Driver installation and management
- BIOS/UEFI configuration
- Hardware and software troubleshooting
- Technical documentation (needs more work)
