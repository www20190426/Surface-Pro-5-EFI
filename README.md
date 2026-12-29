# macOS Monterey EFI for Surface Pro 5

* **型号**：Surface Pro 5 
* **处理器**：Intel Core i5-7300U
* **显卡**：Intel Iris Plus Graphics 620
* **系统**：macOS Monterey 12.5 (21G72)
* **基于**：MediateFrystal/Surface-Pro-5-EFI+ Xiufeng-dev/AirportMarvell
* **硬件概览：**
* **型号名称：**	MacBook Pro
* **型号标识符：**	MacBookPro14,1
* **处理器名称：**	双核Intel Core i5

## 下载


* **surfacepro5 i5+8g+256G+AirportMarvell-88W8897 EFI**
  * 下载 [**GitHub Releases**](https://github.com/www20190426/Surface-Pro-5-EFI/releases/download/surfacepro5-wifi/EFI-surfacepro5-i5.zip)
  * 需要自己生成MLB、SystemSerialNumber、 SystemUUID等信息，填入config.plist文件中。
## 正常工作

* **Type Cover 键盘、触摸板及触摸板手势**
* **合盖检测**
* **SD卡**
* **扬声器**
* **3.5mm 接口**
* **mini DP 接口**
* **麦克风**
* **侧边按钮**
* **丝滑的亮度调节**
* **内置wifi AirportMarvell-88W8897**



## 不工作

* **前后摄像头**
* **内置无线网卡（蓝牙）**
* **Surface Pen 触控笔 压力感应**
* **内置wifi在找不到wifi5G频段**
* **外接minidp转dvi无显示**
  
## bug
* **wifi断开链接后重新连接时找不到原来的ssid，需要重启**

## 未测试

* **触摸和笔没测试** 
* 我没有其他可供测试的配件了
## 安装后感想
* 安装时有不会的可以通过向AI许愿获得，但是有时候AI会偷懒，需要监督。
* surfacepro5性能较差，散热不好，在mac系统下使用没有酣畅淋漓的感觉。而且，Monterey系统已经被淘汰，很多软件不再支持，升级更高版本估计更带不动，因此浅尝而止就可以。正式使用还是装win10或linux更好。
## 序列号检查
** https://checkcoverage.apple.com/user-consent?locale=zh_CN
## 参考文献

* **基础**  
  **EFI 12.5 Mod 7.7z**
  * [**GitHub Releases**](https://github.com/MediateFrystal/Surface-Pro-5-EFI/releases)  
* **增加wifi支持**
  * AirportMarvell（Marvell 88W8897 内置 Wi-Fi）：
   [**GitHub Releases**](https://github.com/Xiufeng-dev/AirportMarvell/releases/latest) 下Monterey档：(AirportMarvell-88W8897-macOS12-Monterey-20261221-V1.1.0-Release.zip)
