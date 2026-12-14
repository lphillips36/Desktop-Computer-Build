# **BIOS Configuration**
I accessed the BIOS to modify a few settings to configure the system's memory performance, enable hardware monitoring settings, and troubleshoot an issue involving the dedicated GPU.
 
An image documenting the BIOS changes is located in the [Software-Setup](./bios-configuration.jpg) directory.
- The image captures the initial BIOS changes, including the temporary Gen4 PCIe setting. The PCIe setting was later restored to Auto.

## XMP/EXPO Profile - (Disabled &rarr; EXPO 1)
I changed this setting from Disabled to EXPO 1 to configure the installed DDR5 memory to operate at its advertised speed and timings rather than its default settings.

## SYS_FAN5_PUMP Fail Warning - (Disabled &rarr; Enabled)
This setting was initially disabled. I enabled it to allow the BIOS to monitor the connected cooling pump and provide a warning if the pump stopped reporting its expected RPM signal.

## CPU_FAN Fail Warning - (Disabled &rarr; Enabled)
This setting was initially disabled. I enabled it to allow the BIOS to monitor the CPU fan and provide a warning if the fan stopped reporting its expected RPM signal.

## PCIe x16 Slot Link Speed - (Auto &rarr; Gen4 &rarr; Auto)
I initially changed this setting from Auto to Gen4 while troubleshooting the dedicated GPU recognition issue, which can be found in the [Troubleshooting](../troubleshooting/issue-2.md) directory. After reseating the GPU did not resolve the issue, I researched possible troubleshooting solutions and found a recommendation to manually lower the PCIe link speed to Gen4.

At the time, I had not yet identified the missing graphics driver as a contributing factor to the issue. After resolving the Wi-Fi driver issue, I installed the available graphics driver through Windows Update. Windows subsequently recognized the dedicated GPU.

I then returned to the BIOS and changed the PCIe x16 Slot Link Speed setting back to Auto. This allowed the motherboard and graphics card to automatically run a supported PCIe connection speed rather than forcing Gen4 speed.
