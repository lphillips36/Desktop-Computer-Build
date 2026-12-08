## BIOS/UEFI Configuration

I went into the BIOS to change a few settings to optimize user experience and address an issue that I was having with the GPU (graphics processing unit). An image documenting the changes I made are located in the [Images](./Desktop-Computer-Build/Documentation/Images/bios-configuration.jpg) directory.

## XMP/EXPO Profile - (Disabled --> EXPO 1)
(I switched this setting from disabled to expo 1 to optimize the use of the AMD CPU. This way the CPU is being utilized better.)

## SYS_FAN5_PUMP Fail Warning - (Disabled --> Enabled)
(This setting was automatically set at disabled so to protect the cpu in case of cooler pump failure, I enabled this setting so in case anything were to happen, the user would be aware of pump failure.)

## CPU_FAN FAIL WARNING - (Disabled --> Enabled)
(This setting was automatically set at disabled so to protect the cpu in case of fan failure, I enabled this setting so in case anything were to happen, the user would be aware of cpu fan failure.)

## PCIe x16 Slot Link Speed - (Auto --> Gen4)
(Explain why I changed this to gen4 because once the computer was turned on it was not registering the GPU and the GPU was not working. I originally reseated the GPU, but that didn't work so I used the internet and looked up the possible solutions and one said to decrease from auto (which the gpu is originally gen5) to gen4. This was before I found out no drivers were pre-installed on this motherboard. Once I saw the driver for the GPU in the microsoft updates, I installed the driver, the GPU turned on and then I went back into the BIOS settings and switched the slot link speed back to auto, which would then run it at the original Gen 5 speed.)
