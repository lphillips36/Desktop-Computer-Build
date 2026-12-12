# Dedicated GPU Driver Not Installed

## Issue:
After completing the Windows installation and creating a user profile, I noticed that Windows did not recognize the dedicated GPU. I checked Task Manager but did not see the expected GPU information under the Performance tab.<br><br>
I initially reseated the GPU to verify that it was properly seated in its PCIe slot, but the issue persisted.

## Research and Troubleshooting:
After resolving the Wi-Fi driver issue, I was able to connect the computer to the internet and access Windows Update.<br><br>
Windows Update identified available driver updates for the newly built desktop, including the graphics driver. I proceeded to download and install the available updates.

## Solution:
1. Connected the computer to the internet after resolving the Wi-Fi driver issue.
2. Navigated to Windows Update in Settings.
3. Downloaded and installed the available graphics driver update.
4. Opened Task Manager and navigated to the Performance tab.
5. Verified that Windows recognized the dedicated GPU.

## What I learned:
- Learned that a newly installed operating system may not automatically include the necessary drivers for all installed hardware.
- Gained experience using Windows Update to obtain and install hardware drivers.
- Learned to use Task Manager's Performance tab to monitor hardware resources, including GPU activity.
