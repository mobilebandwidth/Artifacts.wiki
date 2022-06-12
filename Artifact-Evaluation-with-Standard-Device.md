Here we will introduce the hardware/software configurations of our standard device, and how you can access and conduct the evaluation on it.

## Hardware and Software Configurations

+ Device: HUAWEI HONOR V30
+ Model: OXF-AN00
+ Processor: HUAWEI Kirin 990
+ OS: HarmonyOS 2.0.0
+ WiFi Network: Tsinghua-5G network (WiFi 5, 5-GHz Frequency Band).
+ 4G/5G Network: Currently, our standard device is not equipped with a SIM card so only WiFi access is available. Nevertheless, we will soon make the 4G/5G access available for evaluation.

## Access and Evaluation

The standard device is connected to a laptop through a USB 3.0 cable. On the laptop, you can remotely control the mobile device by using [scrcpy](https://github.com/Genymobile/scrcpy). The laptop can be accessed through [Teamviewer](https://www.teamviewer.com/en/) by using the following ID and password.
```
ID: 548 730 136
Password: ugwjjtc1
```

Upon accessing the laptop,
1. Open the folder `scrcpy-win64-v1.24` on the Desktop (placed in the center-right of the screen).
2. Double click the `scrcpy.exe`, then you will see the screen of the phone.
3. Drag your mouse to the right to flip the page, until you see the following screen, which contains three APPs: 1) Speetest App -- a mainstream commercial BTS with tens of million users. 2) the BTS-APP we implemented and deployed by ourselves. 3) Swiftest -- our BTS.
4. Open BTS-APP and click `START` button, wait for 10 seconds to see the result.
5. Quit BTS-APP, wait 1-2 seconds, open Swiftest and again click `START` button, wait for 1-2 seconds to see the result.
6. Quit Swiftest. You can also perform bandwidth tests using Speedtest for general comparisons. But this is not necessary for evaluation. 

<video id="video" controls="" preload="none" poster="Tutorial">
      <source id="mp4" src="https://raw.githubusercontent.com/mobilebandwidth/Artifacts/main/.github/videos/tutorial.mp4" type="video/mp4">
</videos>


  
