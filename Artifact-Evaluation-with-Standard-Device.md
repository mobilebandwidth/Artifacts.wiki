In order to help evaluators better understand Swiftest, we are now deploying a standard device in our lab for artifact evaluation in a remote manner. Currently, we have made WiFi, 4G, and 5G network available for testing.
Below we will introduce the hardware/software configurations of our standard device, and how you can access and conduct the evaluation on it.

**Tips:** TeamViewer may raise errors such as "Authentication Rejected" from time to time. If you have any difficulty controlling our standard device through TeamViewer, please mail us at yangxinlei19971105@gmail.com or linhao-16@outlook.com. We will restart our standard device, and update the password in order to facilitate your remote access for online evaluation.

## Hardware and Software Configurations

+ Device: HUAWEI HONOR V30
+ Model: OXF-AN00
+ Processor: HUAWEI Kirin 990
+ OS: HarmonyOS 2.0.0 (a variant of Android)
+ WiFi Network: Tsinghua-Secure network (public WiFi, WiFi 5, 5-GHz Frequency Band).
+ 5G Network: China Mobile (around 700 Mbps).
+ 4G Network: China Mobile (around 50 Mbps).

If you want to switch from WiFi networks to 4G/5G networks, just turn off the `WLAN` in the `Settings`. On the other side, if you want to switch from 4G/5G networks to WiFi networks, you can turn on `WLAN` and the device should automatically connect to the Tsinghua-Secure Network.

## Connecting to Standard Device

The standard device is connected to a laptop through a USB 3.0 cable. On the laptop, you can remotely control the mobile device by using [scrcpy](https://github.com/Genymobile/scrcpy). The laptop can be accessed through [TeamViewer](https://www.teamviewer.com/en/) by using the following ID and password. Please download the latest version (15.30.3) of TeamViewer from the official website, otherwise, you could fail to connect to the standard device.
```
ID: 548 730 136
Password: sjhk26f5
```

## Evaluating Swiftest
### Evaluation Under a Certain Network
Upon accessing the laptop,
1. Open the folder `scrcpy-win64-v1.24` on the Desktop (placed in the center-right of the screen).
2. Double click the `scrcpy.exe`, then you will see the screen of the phone.
3. Drag your mouse to the right to flip the page, until you see the following screen, which contains three APPs: 1) Speetest App -- a mainstream commercial BTS with tens of million users. 2) the BTS-APP we implemented and deployed by ourselves. 3) Swiftest -- our BTS.
4. Open BTS-APP and click `START` button, wait for 10 seconds to see the result.
5. Quit BTS-APP, wait 1-2 seconds, open Swiftest and again click `START` button, wait for 1-2 seconds to see the result.
6. Quit Swiftest. You can also perform bandwidth tests using Speedtest for general comparisons. But this is not necessary for evaluation. 

To better facilitate your evaluation, we recorded a short video as a tutorial, which can be found [here](https://www.youtube.com/watch?v=vC4aGSWBCo8).

### Changing Access Type
Similar to the above, we present detailed video tutorials for changing access types on our devices, which can be found [here](https://www.youtube.com/watch?v=LXAA2zxU0nA).

<div align="center">
    <img src="https://raw.githubusercontent.com/mobilebandwidth/Artifacts/main/.github/images/origin.jpeg" width="800px">
</div>
