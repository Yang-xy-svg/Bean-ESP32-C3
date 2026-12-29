# 录音豆 ESP32-C3 · 首个正式版 v0.5.2

适用于录音豆 R5.3。ESP32-C3 负责手机蓝牙通信，通过 SPI 连接 STM32U585。录音和 eMMC 存储由 STM32 负责。本仓库包含 [C3 工程](BeanC3) 和编译所需的 [公共协议](Common)。

## 已验证

- **实机**　C3 烧录和启动成功。Agntora Pro 1.0.17 已连接，正确使用 6E400002 写入、6E400003 通知，电量和容量查询测试显示 `Protocol: Ready`。
- **电脑模拟**　用 6 秒合成录音验证了 WAV 目录格式、下载和断点续传，FAT32 与 exFAT 均通过。

## 已知问题

App 的 Test BLE 只测试通信，不同步文件。当前账号尚未绑定录音豆，文件页为空。设备序列号识别与绑定规则还需确认，实机录音目录、下载及云端上传尚未验证。

> **仅限联调。** 实机验证使用 BLE-TEST 配置。附近能连接的手机可免配对控制录音、下载和删除文件，请仅使用测试录音。此配置关闭 Wi-Fi 和入仓同步。

## 复现实机配置

使用 ESP-IDF 5.5.4 PowerShell，在仓库根目录执行以下命令。请保留两个源码目录的相对位置。

```powershell
cd BeanC3
idf.py -B build-ble-test -D "SDKCONFIG=$PWD/build-ble-test/sdkconfig" -D "SDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.ble-test" build
python tests/check_gatt.py --test
```

检查通过后，将 COM7 换成 C3 的实际下载端口，执行 `idf.py -B build-ble-test -p COM7 flash`。直接运行 `idf.py build` 使用默认配对配置。

首次实机烧录的应用镜像 `BeanC3.bin` SHA-256 为 `9248a67a8f961e48db1eaa85bcc7ba423b84d706a343cffb19a0c0f729e2d68b`，用于核对原始镜像。重新编译的哈希可能随构建时间和环境变化。
