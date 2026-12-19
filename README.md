# ZEEHO-AE4MaxMy25-BIN

本仓库用于存放与 **ZEEHO（极核）AE4 Max My25** 相关的 `GEMINI_PACK` 二进制资源包文件。

仓库内包含两个体积较大的 `.bin` 文件，由于单个文件约 116 MB，超过 GitHub 普通文件 100 MB 的硬限制，因此本仓库已启用 **Git LFS（Large File Storage）** 来管理这些大文件。

---

## 仓库内容

| 文件名 | 大小 | SHA-256 |
| --- | --- | --- |
| `GEMINI_PACK.BIN` | 121,705,472 字节（约 116.07 MB） | `bf76e8c3afed43f5f997e8e62dd748c1b3c95803869724b5c791d53d489caaa6` |
| `GEMINI_PACK_AE4Max_HarmonyOSFonts_TEST.bin` | 121,705,472 字节（约 116.07 MB） | `f2132dc02e8ac9b80c1ee7b498539b8e74dda17a4d1cb979a0fd919ddb870c51` |
| `.gitattributes` | 84 字节 | — |

### 文件说明

- **`GEMINI_PACK.BIN`**
  **官方原版系统固件**。这是未经修改的原始固件文件，作为基准版本保留。

- **`GEMINI_PACK_AE4Max_HarmonyOSFonts_TEST.bin`**
  **在原版基础上修改的固件版本**：以 `GEMINI_PACK.BIN` 官方原版为基础，**仅修改了字体**（对应文件名中的 `HarmonyOSFonts`，即鸿蒙字体），其余内容保持不变。这是用于测试的修改版固件。

> **注意**：以上两个文件大小完全相同（均为 121,705,472 字节），但 SHA-256 校验值不同。原因是修改版仅替换了字体资源，整体字节数未发生变化，但内容已与官方原版不同。

---

## 关于 Git LFS

Git LFS 会将大文件的实际内容存储在单独的 LFS 存储中，而在 Git 仓库里只保留一个约 130 字节的「指针文件」。因此在网页上直接查看这些 `.bin` 文件时，看到的会是类似下面的指针内容，这是正常现象：

```
version https://git-lfs.github.com/spec/v1
oid sha256:bf76e8c3afed43f5f997e8e62dd748c1b3c95803869724b5c791d53d489caaa6
size 121705472
```

只有通过 Git LFS 正确拉取后，才能获取到真正的 116 MB 文件内容。

---

## 如何克隆本仓库

### 1. 安装 Git LFS

在克隆之前，需要先安装 Git LFS。安装方式取决于你的操作系统：

- **macOS（使用 Homebrew）**：`brew install git-lfs`
- **Windows**：从 [Git LFS 官网](https://git-lfs.com/) 下载安装包，或通过 `winget install GitHub.GitLFS`
- **Linux（Debian/Ubuntu）**：`sudo apt-get install git-lfs`

安装完成后，执行一次全局初始化（只需执行一次）：

```bash
git lfs install
```

### 2. 克隆仓库

```bash
git clone https://github.com/playercc-cn/ZEEHO-AE4MaxMy25-BIN.git
cd ZEEHO-AE4MaxMy25-BIN
```

如果 Git LFS 已正确安装，克隆时会自动下载大文件。如果克隆后 `.bin` 文件仍然只有约 130 字节，可以手动拉取：

```bash
git lfs pull
```

### 3. 校验文件完整性

拉取完成后，建议用 SHA-256 校验文件是否与原始文件一致：

```bash
shasum -a 256 GEMINI_PACK.BIN GEMINI_PACK_AE4Max_HarmonyOSFonts_TEST.bin
```

macOS / Linux 使用上面的命令，Windows 可使用：

```powershell
Get-FileHash GEMINI_PACK.BIN -Algorithm SHA256
```

校验结果应与上表中的 SHA-256 值一致。

### 4. 查看 LFS 跟踪状态

```bash
git lfs ls-files
```

输出会列出所有由 LFS 管理的文件及其对应的对象 ID。

---

## 常见问题

**Q：为什么在 GitHub 网页上打开 `.bin` 文件只看到几行文字？**
A：那是 LFS 指针文件，不是损坏。按上面的说明安装 Git LFS 并克隆即可获得真实文件。

**Q：直接下载 ZIP 可以吗？**
A：可以。通过 GitHub 页面下载 ZIP 或仓库归档时，LFS 大文件会被正确包含在下载包中。

**Q：这两个文件有什么区别？**
A：`GEMINI_PACK.BIN` 是官方原版系统固件；`GEMINI_PACK_AE4Max_HarmonyOSFonts_TEST.bin` 是在原版基础上仅修改字体的测试版。两者大小一致但内容不同，故分别保留。

---

## 许可证

本仓库仅用于文件存储与备份，未指定开源许可证。如需使用，请联系仓库所有者。
