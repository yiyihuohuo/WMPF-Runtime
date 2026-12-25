# WMPF Runtime

WMPF Runtime 5.10.7300.414 —— WMPFWorkbench-go 所需的小程序运行库，同时提供 Windows x64 与 Linux x64 两个平台版本。本仓库只保存运行库文件，不包含账号、票据、日志或任何用户数据。

完整运行库通过 [Releases](https://github.com/yiyihuohuo/WMPF-Runtime/releases/tag/runtime-5.10.7300.414-full) 发行版包分发（与 Windows 版一致，不使用 Git LFS）：

| 发行版包 | 平台 | 内容 |
| --- | --- | --- |
| `WMPF-Runtime-5.10.7300.414-full.zip` | Windows x64 | `host/`、`runtime/`、`SHA256SUMS.txt` |
| `WMPF-Runtime-5.10.7300.414-linux-x64.zip` | Linux x64 | `host/`、`runtime/`、`SHA256SUMS.txt` |

两个 zip 均包含对应平台的**全部**运行库文件（含超过 GitHub 单文件 100 MB 限制的 `runtime/flue.dll` 与 Linux `runtime/WeChatAppEx`）；仓库树内仅保存 100 MB 以下的文件，这两个大文件只随发行版包提供。Windows 与 Linux 运行库不可混用；该版本经过 SHA-256 校验，其他 WMPF 版本不能替代。

## Windows 使用方式

1. 下载 [WMPF-Runtime-5.10.7300.414-full.zip](https://github.com/yiyihuohuo/WMPF-Runtime/releases/download/runtime-5.10.7300.414-full/WMPF-Runtime-5.10.7300.414-full.zip) 并解压。
2. 在解压目录校验：`certutil -hashfile runtime\flue.dll SHA256`（对照包内 `SHA256SUMS.txt`），或安装 Git Bash 后执行 `sha256sum -c SHA256SUMS.txt`。
3. 将 `host\` 与 `runtime\` 整体复制到工作台根目录的 `runtime\5.10.7300.414\`，保持 `host/` 与 `runtime/` 子目录结构不变。

## Linux 使用方式

1. 下载 [WMPF-Runtime-5.10.7300.414-linux-x64.zip](https://github.com/yiyihuohuo/WMPF-Runtime/releases/download/runtime-5.10.7300.414-full/WMPF-Runtime-5.10.7300.414-linux-x64.zip) 并解压。
2. 在解压目录校验：`sha256sum -c SHA256SUMS.txt`。
3. 将 `host/` 与 `runtime/` 整体复制到运行库根目录（默认 `/opt/wechat/RadiumWMPF`，即 `RadiumWMPF/` 下保持 `host/` 与 `runtime/` 结构）：

   ```sh
   sudo mkdir -p /opt/wechat/RadiumWMPF
   sudo cp -a host runtime /opt/wechat/RadiumWMPF/
   ```

4. 赋予可执行文件权限：

   ```sh
   sudo chmod +x /opt/wechat/RadiumWMPF/runtime/WeChatAppEx \
                /opt/wechat/RadiumWMPF/runtime/WeChatAppEx_sandbox \
                /opt/wechat/RadiumWMPF/runtime/crashpad_handler
   ```

5. 启动 Linux 主程序时默认读取 `/opt/wechat/RadiumWMPF`；若安装在其他位置，用 `-runtime` 指定该目录（程序会自动追加 `/runtime`）：

   ```sh
   ./wmpf-mcp -gui -runtime /opt/wechat/RadiumWMPF
   ```

## 校验

每个发行版包内均附带 `SHA256SUMS.txt`，列出该平台全部文件的 SHA-256 值；解压后在该目录执行 `sha256sum -c SHA256SUMS.txt` 即可校验完整性。仓库根目录的 `SHA256SUMS.txt` 覆盖 Windows 与 Linux 全部 68 个文件。
