# 录音豆 ESP32-C3 · 0.5.3 声控调节版

ESP32-C3 通过蓝牙 NUS 与手机通信，通过 SPI 将 F7 声控读写和文件操作转交给 [STM32U585](https://github.com/Yang-xy-svg/STM32-Bean/tree/bean-v0.5.3)。配套 [AudioAPP](https://github.com/Yang-xy-svg/AudioAPP/tree/bean-v0.5.3) 可调节分贝阈值和人声检测窗口。用 VS Code 打开 [BeanC3](BeanC3)，保留同级 [Common](Common)。

自有 App 已成功列出并下载录音。甲方 App 的电量和容量查询偶有写入失败，大目录可能报结束帧不完整。此版逐条回传清单，尚未加入 0.5.4 的批量优化。主控重启后声控参数恢复默认值。

> **仅限联调。** 实机验证使用 BLE-TEST 配置。附近能连接的手机可免配对控制录音、下载和删除文件，请仅使用测试录音。此配置关闭 Wi-Fi 和入仓同步。

## 复现实机配置

使用 ESP-IDF 5.5.4 PowerShell，在仓库根目录执行以下命令。请保留两个源码目录的相对位置。

```powershell
cd BeanC3
idf.py -B build-ble-test -D "SDKCONFIG=$PWD/build-ble-test/sdkconfig" -D "SDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.ble-test" build
python tests/check_gatt.py --test
```

检查通过后，将 COM7 换成 C3 的实际下载端口，执行 `idf.py -B build-ble-test -p COM7 flash`。直接运行 `idf.py build` 使用默认配对配置。
