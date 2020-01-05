There are community-tested results on controllers with **overclocked USB polling of 1ms**.
They are fairly credible, although wireless performance such as Bluetooth can really vary user to user.

## Performance Ranking
**OnTime** indicates how often your input makes it in the same frame (no input lag) on average, in a 60fps game. The rest will usually make it in the next frame. However, any value that's above 16.66ms (see maximum value for a quick look) will be 2 frames late.

![](https://i.imgur.com/TN4Mfmb.png)

Sorted by fastest on average (ms):

|Vendor| Controller (variant)| Mode | OnTime | Avg (ms)| Min (ms)  | Max (ms)  |
| ------------- | :-------------: |:-------------:|:-------------:|---:| ---:| ---:|
| Buffalo | **iBuffalo Classic** | Wired | **95.86%** | [0.69](https://user-images.githubusercontent.com/31185814/71338257-d5f1d680-2557-11ea-9e34-4b66dabc3234.png) | 0.19 | 1.19|
| 8bitdo |**SFC30** <br>(1st Rev.) | Wired | **94.96%** | [0.84](https://i.imgur.com/X1iS5VV.png) | 0.32 | 1.34|
| 8bitdo | **M30** <br>(Genesis Mini & Switch) | Wired | **93.70%** |[1.05](https://i.imgur.com/OIU7qqa.png) | 0.47 | 1.62|
| bootsector | **LLOAD** | Wired | **89.98%** | [**1.67**](https://i.imgur.com/BGzjPrG.png)| 1.18 | 2.18|
| Hori | **Fighting Commander**<br>PS4 | Wired | **89.26%** | [**1.79**](https://i.imgur.com/eDifhXH.png)| 0.53 | 3.15|
| Sony | **DualShock 4** <br>(2nd Rev.) | Wired | **78.64%** | [**3.56**](https://i.imgur.com/H0QCDZr.png) | 3.03 | 4.08|
| 8bitdo | **SFC30** <br>(1st Rev.) | BT | **66.76%** | [**5.54**](https://i.imgur.com/l8JUMZa.png) | 3.49 | 9.41|
| 8bitdo | **M30** <br>(Bluetooth) | Wired | **65.56%** | [**5.74**](https://i.imgur.com/3rfZmEe.png) | 0.32 | 11.10|
| Sony  |**DualShock 4** <br>(2nd Rev.) | BT 4ms  | **59.74%** | [**6.71**](https://i.imgur.com/FyxE4bS.png) | 3.50 | 10.04|
| 8bitdo | **M30** <br>(Genesis Mini & Switch) | 2.4GHz | **35.20%** | [**10.80**](https://i.imgur.com/1xXWxtB.png) | 2.96 | 20.08|
| 8bitdo | **M30** <br>(Bluetooth) | BT| **33.88%** | [**11.02**](https://i.imgur.com/aZwPtiS.png) | 4.28 | 16.21|
| Retrolink | **Saturn Classic** | Wired  | **30.46%** | [**11.59**](https://i.imgur.com/QdO2TWd.png) | 0.52 | 22.68 |


## Adding Your Results
If you have new data that's not on here, please open a request: https://github.com/eniva/MisSTer_Guides/issues

- Test Method should be explained in detail.

- Must use the 1ms polling setting.

- Number of Samples must be 1000 minimum.

- All data should be available for the table.

- It must be tested with the [NES_Input_Lag_Test](https://github.com/eniva/MisSTer_Guides/blob/master/uploads/NES_Lag_Tester.rbf). Built by [Rysha](https://github.com/Kitrinx/).

## Sources

|Vendor| Controller (variant) | Mode| Source | Tester
| ------------- | :-------------: |:-------------:|:-------------:|:-------------:|
| Hori | **Fighting Commander** | USB Wired | [Graph](https://i.imgur.com/eDifhXH.png) |Beatrice|
| Buffalo | **iBuffalo Classic** | USB Wired | [Graph](https://user-images.githubusercontent.com/31185814/71338257-d5f1d680-2557-11ea-9e34-4b66dabc3234.png) |James-F|
| 8bitdo |**SFC30** <br>(1st Rev.) | USB Wired |[Graph](https://i.imgur.com/X1iS5VV.png)|James-F|
| 8bitdo | **M30** <br>(Genesis Mini & Switch) | USB Wired |[Graph](https://i.imgur.com/OIU7qqa.png)|jorge_|
| bootsector | **LLOAD** | USB Wired |[Graph](https://i.imgur.com/BGzjPrG.png)|jorge_|
| Sony | **DualShock 4** <br>(2nd Rev.) | USB Wired |[Graph](https://i.imgur.com/H0QCDZr.png)|James-F|
| 8bitdo | **SFC30** <br>(1st Rev.) | Bluetooth | [Graph](https://i.imgur.com/l8JUMZa.png)|James-F|
| 8bitdo | **M30** <br>(Bluetooth) | USB Wired |[Graph](https://i.imgur.com/3rfZmEe.png)|jorge_|
| Sony  |**DualShock 4** <br>(2nd Rev.) | Bluetooth|[Graph](https://i.imgur.com/FyxE4bS.png)|James-F|
| 8bitdo | **M30** <br>(Genesis Mini & Switch) | USB Wireless|[Graph](https://i.imgur.com/1xXWxtB.png)|jorge_|
| 8bitdo | **M30** <br>(Bluetooth) | Bluetooth |[Graph](https://i.imgur.com/aZwPtiS.png)|James-F|
| Retrolink | **Saturn Classic** | USB Wired |[Graph](https://i.imgur.com/QdO2TWd.png)|James-F|