# SiFli Web Flasher 本地镜像说明

本目录是思澈官方 Web Flasher（`https://wiki.sifli.com/tools/sftool/index.html`）的前端镜像，
供 chenread 固件发布站在本站直接在线烧录 SF32LB57 使用，避免跳转到外部站点。

## 第三方来源

- 官方前端：`index.html`、`index-jB6sYb6c.js`、`index-DjVlJ7gL.css`、
  `sftool_web_bg-DvYn_JzC.wasm`，取自思澈官方 Web Flasher，未改动。
- 核心协议：OpenSiFli sftool（Apache License 2.0），编译为 WebAssembly。
  项目地址：`https://github.com/OpenSiFli/sftool`
- 参考实现：BoBoOS 网页烧录站的思澈模块（`https://bobo.sh.creativone.cn/flash`），
  其 `NOTICE.md` 说明了由官方 sftool 前端移植的 TypeScript 实现，
  其中串行下载模式的握手序列与更长擦除超时被本站吸收。

## 本站补丁

- `index-sifli-p1.js`：以官方 `index-jB6sYb6c.js` 为基础，做以下四处精确字符串替换，其余逐字节一致。
- `index-sifli-p2.js`：在 p1 基础上再加一处烧录后自动复位。
- `index-sifli-p3.js`：在 p2 基础上再加一处「烧录后自动抓 12 秒启动日志」（当前使用版本）。

p1 的四处替换：

1. 串口类新增 `setDtr()`，调用 `port.setSignals({dataTerminalReady})`。
2. 打开串口时同时拉低 DTR 与 RTS（官方只拉低 RTS）。
3. 连接芯片的 10 次重试中，先置 `DTR=1` 再置 `RTS=1`，100ms 后 `RTS=0`（官方无 DTR 步骤）。
   SF32LB57 EPD（gyd7n6）的自动下载电路依赖 DTR+RTS 组合复位进入 bootrom；
   官方仅切 RTS 会在该板上出现「无法进入调试模式：等待串口数据超时」。
4. 整片擦除超时从 30 秒延长到 90 秒，适配本固件 11.5MB 的分区镜像。

p2 追加的第五处替换：烧录全部完成后拉低 DTR 并调用 wasm 的 `soft_reset_command()` 发送软复位（官方 JS 定义了该方法但从未调用；bobo 站会调用）。

p3 追加的第六处替换：软复位后先 `discardInput()` 清空缓冲，再通过已建立的串口连接持续读取 12 秒，
将设备启动日志逐行以 `[BOOT]` 前缀输出到状态栏，复刻 bobo 站 `录制设备启动日志（8 秒）` 的做法
（本站延长到 12 秒以覆盖 chenread 的 6 段启动日志）。这样无需另开串口查看器即可定位白屏卡在哪一阶段。
原理：芯片复位后串口不断开，`pumpReads()` 持续把数据推入 `rx` 队列，p3 从该队列消费并解码显示。

补丁只影响浏览器端脚本，不改 wasm 协议模块，也不改固件包内容。
