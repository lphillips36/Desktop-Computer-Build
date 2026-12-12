# WIFI Driver Not Installed
  
| What happened: |
| --- |
| As I was setting up Windows I wasn't able to configure the WIFI in the initial Windows Installation because the computer lacked the WIFI driver and I was nowhere near an ethernet port to bypass this issue. |
    
| What I researched: |
| --- |
| On a separate computer, I utilized the Internet and found there was a way to bypass the WIFI setup portion of the Windows configuration using the command prompt and the command oobe/bypassnro.
  I searched for more information on this motherboard on why I could not setup the WIFI during Windows configuration and it was due to WIFI 7 being relatively new that sometimes Windows installation does not have a driver for them yet (FIX THIS). I then searched for the manufacturer--Gigabyte--and located their support page which included a list of different types of drivers. I used the box the motherboard came in to identify the revision of the motherboard I had to verify I was on the correct version of the support page. There were two types of WIFI drivers for this--RealTek and MediaTek--and the box was not specific to which driver this motherboard required. (talk about needed third-party app 7-zip to extract the driver files out of the .exe file from the motherboard manufacturer website) |
    
| Solution: |
| --- |
| I downloaded the driver and extracted it within an empty flashdrive and used third-party application 7-zip to extract the files from the .exe application. I then moved the flashdrive to the new computer and installed the driver and setup the WIFI on the new computer. |
    
| What I learned: |
| --- |
| I am disappointed in how long it took me to fix this issue. I am familiar with needing to update drivers, but this was the first time I have had to troubleshoot drivers, especially within the setup of Windows. Next time I have this issue, I will know what to look for. (FIX THIS.) |

> [!NOTE]
> At the time, I was unaware that due to WIFI 7 being somewhat new some motherboards were not preinstalled with a wifi driver.
