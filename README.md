# macchina for TerraMaster TOS

使用 `macchina` 在终端查看 TNAS 的系统和硬件摘要。上游开发者为 Aziz Ben Ali，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-macchina/releases)

只显示正在运行的 Linux 内核版本。

```sh
macchina --show kernel --long-kernel
```

## 隐私与来源

命令根据所选项目读取本机系统信息。示例只将内核信息显示在终端。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/Macchina-CLI/macchina) · [二进制发行](https://github.com/Macchina-CLI/macchina/releases/tag/v6.4.0)
