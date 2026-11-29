# ChenRead 思澈 0.5.1

完整的 chenread 0.5.1 系统移植到思澈 SF32LB57（sf32lb57-epd-gyd7n6_hcpu，4.7 寸 684×1216 墨水屏）的公测固件。

> 版本说明：对外称「思澈 0.5.1」；技术标识 `0.5.1-sifli57` 仅用于文件名与清单，
> 与「小纸 Pico 0.5.1」「Metalio 0.5.1-metalio-s31」三条发布线严格独立，互不覆盖。

## 包含内容

- 四 tab：微信读书 / 书架 / 文件管理 / 设置
- 锁屏 PIN（PBKDF2-HMAC-SHA256，密码设后掉电保留）
- WiFi 连接与网络能力查询、真实 HTTPS 传书
- 大内存（PSRAM）与平台语音能力查询
- 预装 chenrd 主应用（fs 分区容量 4.59MB，为容纳完整 chenread 本体，本版只预装 chenrd；其它官方示例应用未预装，可在设备「应用管理」中另装）

## 在线烧录

本固件包 `chenread-0.5.1-sifli57.zip` 已按思澈官方 `sftool_param.json` 格式打包，可直接用官方 Web Flasher 在线烧录：

```
https://wiki.sifli.com/tools/sftool/index.html?chip=SF32LB57&flash=nor&zip=<本 ZIP 的直链>
```

步骤：

1. 电脑用 Chrome / Edge 打开上面的链接（ZIP 会自动载入）。
2. 用数据线连接开发板 USB（串口）。
3. 点「连接设备」选择对应串口。
4. 首刷建议在烧录器中勾选「整片擦除」，再点「开始烧录」。
5. 烧录完成后设备自动重启进入 chenread。

> 在线烧录核心为思澈官方开源工具 sftool（Apache-2.0）编译的 WebAssembly 模块，通过浏览器 WebSerial 与芯片通信，无需安装客户端。

## 命令行烧录（可选）

解压 ZIP 后，在激活 SiFli-SDK 环境的终端执行：

```
sftool -c SF32LB57 -m nor -p COMxx -b 460800 write_flash --verify -e @sftool_param.json
```

或按 `sftool_param.json` 里列出的文件/地址逐段写入。

## 本版启动路径修复（针对"打开桌面卡死"）

- 硬件能力自检（WiFi 频段/网络/麦克风/翻页器查询）已从 GUI 启动线程移到独立低优先级线程，且不再调用 `wlan_service_set_band`——原实现会在首帧阶段打断开机 WiFi 扫描/连接并取全局互斥锁。
- 启动过程增加 6 段串口日志；若真机出现白屏或触摸无响应，从串口最后一行即可定位卡点：

```
[chenrd] boot stage 1/6: settings init
[chenrd] boot stage 2/6: framebuffer alloc
[chenrd] boot stage 3/6: home page enter
[chenrd] boot stage 4/6: LVGL input layer
[chenrd] boot stage 5/6: first frame push
[chenrd] boot stage 6/6: desktop ready
[chenrd] HW: 5G=... net_ready=... mic=... asr=... pageturn_central=...
```

若停在 stage 2，多为 PSRAM 分配失败；停在 stage 5 且出现 `panel push FAILED`，说明 LCD 设备未就绪。请把串口日志完整发回。

## 已知限制

- 蓝牙翻页器（HID central）尚未实现，官方平台也未提供该能力。
- 设备端联网 OTA 暂不支持，升级需重新烧录。
- 当前为公测版，未做长时间真实硬件稳定性验证。

## 校验

`manifest.json` 内含每段镜像与整包的 SHA-256，烧录前可核对。
