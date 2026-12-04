# Payload Dumper

原生 Win32 C 图形界面，不需要 Python、Tk、.NET 或额外安装运行库。
支持 Windows 7 SP1 及以上；已在当前 Windows 电脑验证，旧系统尚未实机测试。

## 软件截图

![Payload Dumper 软件界面](assets/screenshot-v1.0.6.png)

## 运行

双击项目根目录的 `PayloadDumperGUI.exe`（64 位），或选择对应便携包：

```text
dist/win-x64/                 dist/win-x86/
  PayloadDumperGUI.exe          PayloadDumperGUI.exe
  bin/                         bin/
    payload_dumper.exe           payload_dumper.exe
    arbextract.exe               arbextract.exe
    updater.exe                  updater.exe
  licenses/                    licenses/
```

32 位系统使用 x86 包；64 位系统优先使用 x64 包，适合大型 ROM。
每个包中的主程序和两个工具均为同一架构。移动时请携带完整目录。
工具路径始终相对于主程序定位，不依赖当前工作目录或 PATH。

下载：[GitHub Releases](https://github.com/daxiaamu/PayloadDumper_GUI/releases/latest)。

- 浏览、拖入本地 `payload.bin` / OTA ZIP，或粘贴 HTTP/HTTPS 链接。
- 输出目录留空时，在主程序目录创建 `output_文件名`；链接使用 `output`。
- 分区留空提取全部，或填写 `boot,init_boot,vendor_boot` 等逗号分隔名称。
- 线程数留空自动选择，也可指定 1–256。
- 「列出分区」只读取分区列表。
- 「元数据 / 内核版本」依次运行两个查询；某些包不包含 ZIP 元数据或内核，相关查询会报错并保留日志。
- 「检查 ARB」通过本项目的 dumper 提取 `xbl_config.img`，再调用 koaaN 的 arbextract；不使用 dumper 的内置 `--arb` 替代。
- ARB 临时文件使用系统临时目录中的唯一任务目录，结束后清理。
- 后台运行期间可查看、复制或清空日志；「取消任务」会结束子进程。
  日志不回显执行命令；解包进度在同一逻辑行刷新，不随每个操作新增一行。进度条仅在任务运行时显示，完成、失败或取消后隐藏。
  关闭窗口也会先取消任务。已写入的部分解包镜像会保留，不能视为完整镜像。
- 可把文件拖到主程序图标上，或通过 `PayloadDumperGUI.exe "D:\ROM\ota.zip"` 预填输入。

HTTP 链接需要服务器支持 Range；增量包及格式支持范围以 payload_dumper_C 为准。
重新解包到已有目录时，工具可能覆盖同名镜像，请选择合适的输出目录。

## 来源

- payload_dumper：本地 `D:\myproject\Payload_Dumper_C`，GPL-3.0；详见
  `third_party/payload_dumper_C/ORIGIN.md` 和该项目的 LICENSE、README。
- arbextract：[koaaN/arbextract](https://github.com/koaaN/arbextract)，MIT；固定提交
  `320efd96ded606b6bbf9c0c9d04ceb35caba32a6`。上游解析源码原样保留，
  增加 Windows Unicode 命令行/文件路径适配，以支持中文路径。
- 主程序图标：本项目自行绘制的分层镜像与提取箭头。
- 更新器 ZIP 解压：miniz tinfl，MIT；JSON 分词：jsmn，MIT。源码及许可证位于 `third_party/`。
