# WMPF Runtime

WMPF Runtime 5.10.7300.414 —— WMPFWorkbench-go 所需的小程序运行库，同时提供 Windows x64 与 Linux x64 两个平台版本。本仓库只保存运行库文件，不包含账号、票据、日志或任何用户数据。

## 目录结构

| 平台 | 路径 | 说明 |
| --- | --- | --- |
| Windows x64 | `runtime/`、`host/`、`file_component.xml` | 位于仓库根目录，沿用原有结构 |
| Linux x64 | `linux/runtime/`、`linux/host/` | 与 Windows 版结构一致，位于 `linux/` 子目录 |

## Windows 使用方式

将仓库根目录的 `runtime/`、`host/`（以及 `file_component.xml`）整体复制到工作台根目录的 `runtime/5.10.7300.414/`，保持 `runtime/` 和 `host/` 子目录结构不变。

## Linux 使用方式

将 `linux/` 下的 `runtime/` 和 `host/` 整体复制到运行库根目录（即 `RadiumWMPF/` 对应位置，例如 `/opt/wechat/RadiumWMPF/`），保持 `runtime/` 和 `host/` 子目录结构不变。Linux 下的可执行文件（`runtime/WeChatAppEx`、`runtime/WeChatAppEx_sandbox`、`runtime/crashpad_handler` 等）如无执行权限，请先执行：

```sh
chmod +x /opt/wechat/RadiumWMPF/runtime/WeChatAppEx \
         /opt/wechat/RadiumWMPF/runtime/WeChatAppEx_sandbox \
         /opt/wechat/RadiumWMPF/runtime/crashpad_handler
```

Windows 与 Linux 运行库不可混用；该版本经过 SHA-256 校验，其他 WMPF 版本不能替代。

## 校验与下载

超过 GitHub 单文件 100 MB 限制的两个大文件（Windows 的 `runtime/flue.dll` 与 Linux 的 `linux/runtime/WeChatAppEx`）使用 Git LFS 存储，其余文件均为普通 Git 文件；克隆含 LFS 文件时需先安装 LFS：

```sh
git lfs install
git clone https://github.com/yiyihuohuo/WMPF-Runtime.git
```

`SHA256SUMS.txt` 包含 Windows 与 Linux 全部文件的 SHA-256 校验值，可在仓库根目录执行：

```sh
sha256sum -c SHA256SUMS.txt
```
