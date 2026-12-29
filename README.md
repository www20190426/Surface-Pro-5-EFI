# macOS Monterey EFI for Surface Pro 5

* **型号**：Surface Pro 5 
* **处理器**：Intel Core i5-7300U
* **显卡**：Intel Iris Plus Graphics 620
* **系统**：macOS Monterey 12.5 (21G72)
* **基于**：MediateFrystal/Surface-Pro-5-EFI
* **硬件概览：**
* **型号名称：**	MacBook Pro
* **型号标识符：**	MacBookPro14,1
* **处理器名称：**	双核Intel Core i5
* **处理器速度：**	2.71 GHz
* **处理器数目：**	1
* **核总数：**	2
* **L2缓存（每个核）：**	256 KB
* **L3缓存：**	3 MB
* **超线程技术：**	已启用
* **内存：**	8 GB
* **系统固件版本：**	529.140.2.0.0
* **操作系统加载程序版本：**	540.120.3~37
* **SMC版本（系统）：**	2.43f10
* **序列号（系统）：**	*



## 下载


* **surfacepro5 i5+8g+256G EFI**
  * 下载 [**GitHub Releases**](https://github.com/www20190426/Surface-Pro-5-EFI/releases/download/surfacepro5-wifi/EFI-surfacepro5-i5.zip)
  * 需要自己生成MLB SystemSerialNumber SystemUUID等信息，填入config.plist文件中。
      ···
  <key>PlatformInfo</key>
	<dict>
		<key>Automatic</key>
		<true/>
		<key>CustomMemory</key>
		<false/>
		<key>Generic</key>
		<dict>
			<key>AdviseFeatures</key>
			<false/>
			<key>MLB</key>
			<string>*</string>
			<key>MaxBIOSVersion</key>
			<false/>
			<key>ProcessorType</key>
			<integer>0</integer>
			<key>ROM</key>
			<data>xmeVjcsU</data>
			<key>SpoofVendor</key>
			<true/>
			<key>SystemMemoryStatus</key>
			<string>Auto</string>
			<key>SystemProductName</key>
			<string>MacBookPro14,1</string>
			<key>SystemSerialNumber</key>
			<string>*</string>
			<key>SystemUUID</key>
			<string>*</string>
		</dict>
		<key>UpdateDataHub</key>
		<true/>
		<key>UpdateNVRAM</key>
		<true/>
		<key>UpdateSMBIOS</key>
		<true/>
		<key>UpdateSMBIOSMode</key>
		<string>Create</string>
		<key>UseRawUuidEncoding</key>
		<false/>
	</dict>
    ···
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
* **内置wifi**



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
## 序列号检查
** https://checkcoverage.apple.com/user-consent?locale=zh_CN
## 参考文献

* **基础**  
  **EFI 12.5 Mod 7.7z**
  * [**GitHub Releases**](https://github.com/MediateFrystal/Surface-Pro-5-EFI/releases)  
* **增加wifi支持**
  * AirportMarvell（Marvell 88W8897 内置 Wi-Fi）：
   [**GitHub Releases**]((https://github.com/Xiufeng-dev/AirportMarvell/releases/latest SP5) 下
   Monterey 档：(AirportMarvell-88W8897-macOS12-Monterey-20261221-V1.1.0-Release.zip)
