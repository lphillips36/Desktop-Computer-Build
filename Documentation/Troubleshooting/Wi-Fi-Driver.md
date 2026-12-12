# Wi-Fi Driver Not Installed
  
## What happened:
During the initial Windows installation, I was unable to configure a Wi-Fi connection because Windows did not recognize the motherboard's wireless adapter. I was also unable to connect the computer to Ethernet because it was not near an available Ethernet port.
    
## Research and Troubleshooting:
I used a separate computer with internet access to research possible solutions.<br><br>
First, I researched how to bypass the network connection requirement during Windows installation. I found that the `OOBE\BYPASSNRO` command could be executed through Command Prompt to bypass the network setup requirement and continue with Windows configuration.<br><br>
After completing the initial Windows setup, on a separate computer I investigated why the wireless adapter was not recognized. The motherboard supports Wi-Fi 7, and I learned that Windows installation media might not include the necessary drivers for newer wireless hardware.<br><br>
I navigated to Gigabyte's official motherboard support page to locate the appropriate wireless driver. I used the motherboard's packaging to identify its hardware revision and ensure I was accessing the correct support page.<br><br>
The support page provided Realtek as a Wi-Fi driver so I downloaded this as it was the appropriate driver for this motherboard.<br><br>
I also had to research how to extract the driver files from the manufacturer's `.exe` installer. I used the open-source application 7-Zip to extract the files onto a USB flash drive so they could be transferred and installed on the new computer.
    
## Solution:
1. Downloaded the appropriate Wi-Fi driver from Gigabyte's official motherboard support page using a separate computer.
2. Used 7-Zip to extract the driver files from the downloaded `.exe` installer.
3. Copied the extracted driver folder to a USB flash drive.
4. Connected the USB flash drive to the newly built desktop.
5. Installed the wireless driver using the extracted files.
6. Verified that Windows recognized the wireless adapter and was able to connect to Wi-Fi.
    
## What I learned:
- This troubleshooting experience helped me better understand the relationship between hardware compatibility, operating system installation, and device drivers.
- Although I was familiar with the purpose of device drivers, this was my first experience troubleshooting a missing wireless driver during an initial Windows installation. 
- I learned how to use Command Prompt to bypass the Windows network requirement, navigate a motherboard manufacturer's support page, identify motherboard revisions, and extract driver files from a self-extracting installer using 7-Zip.
