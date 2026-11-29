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

本固件包 `chenread-0.5.1-sifli57.zip` 已按思澈官方 `sftool_param.json` 格式打包。本站已内置官方 Web Flasher 的同一份前端（HTML/JS/CSS/WASM 原样镜像），**无需跳转到 wiki.sifli.com**，直接在本站打开烧录器：

```
https://chenread.pages.dev/tools/sftool/index.html?chip=SF32LB57&flash=nor&zip=<本 ZIP 的直链>
```

> 说明：WebSerial 串口权限要求页面位于浏览器顶层上下文，因此不能用 iframe 把官方站嵌进发布站；把官方前端镜像到本站同域名下，效果等同内嵌，且避免在外部站与发布站之间来回跳转。

步骤：

1. 电脑用 Chrome / Edge 打开发布站的思澈卡片，点「打开在线烧录器」（ZIP 会自动载入）。
2. 用**数据线**连接开发板 USB（串口），确认设备管理器中出现的串口号。
3. 点「选择串口」选中该串口。
4. 若提示「无法进入调试模式：等待串口数据超时」：这是芯片没进下载模式，不是网页问题。先把板子断电，按住 BOOT 键再上电（或按 RESET 后立刻点「开始烧录」），让芯片停在 bootrom；也可尝试换 USB 口/数据线、关闭占用该串口的其它程序。
5. 首刷建议勾选「整片擦除」，再点「开始烧录」。
6. 烧录完成后设备自动重启进入 chenread。

> 在线烧录核心为思澈官方开源工具 sftool（Apache-2.0）编译的 WebAssembly 模块，通过浏览器 WebSerial 与芯片通信，无需安装客户端。镜像文件位于 `tools/sftool/`，详见该目录 `NOTICE.md`。

### 相对官方烧录器的本地修复

参考 BoBoOS 网页烧录站的思澈实现（`bobo.sh.creativone.cn/flash`），对官方 JS 做了四处最小补丁（见 `tools/sftool/NOTICE.md`）：

- **DTR+RTS 握手**：官方连接时只切 RTS；本站先置 DTR=1 再切 RTS，适配 SF32LB57 EPD（gyd7n6）的自动下载电路。官方原版在该板上会报「无法进入调试模式：等待串口数据超时」。
- 打开串口时 DTR/RTS 同时拉低。
- 整片擦除超时 30 秒 → 90 秒（本包 11.5MB）。
- 烧录完成后由脚本发送软复位命令，设备自动重启（官方定义该方法但从未调用）。
- 页头增加「返回 chenread 固件发布站」链接。

WASM 协议模块与固件包本身未改动；若补丁后仍无法连接，再按上面的 BOOT/RESET 手动方式操作。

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
