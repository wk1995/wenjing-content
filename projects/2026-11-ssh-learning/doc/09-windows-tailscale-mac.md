---
status: draft
updated: 2026-11-14
level: practical
---

# 09 从 Windows 通过 Tailscale 登录 Mac Studio

完成后，在 Windows 的 PowerShell 输入 `ssh work-enter-mac-studio`，就能用公钥登录 Mac。Tailscale 负责让两台设备跨网络连通，Mac 的“远程登录”负责接收 SSH，公钥负责验证 Mac 账号的登录权限。这个流程适用于用普通 OpenSSH 登录的场景。[Tailscale 的 SSH 连接说明](https://tailscale.com/docs/reference/ssh-over-tailscale)

文中的 `100.101.102.103` 和 `macuser` 都是示例。执行前换成目标 Mac 的 Tailscale IPv4 地址和 macOS 短账号名。别名 `work-enter-mac-studio` 可以原样保留。

## 1. 确认 Mac 的地址和主机指纹

如果有人帮你配置 Mac，请对方提供这三项。自己配置时，在 **Mac Studio 本机**执行以下检查。

1. 在「系统设置 → 通用 → 共享 → 远程登录」确认服务已开启，并确认你的 Mac 账号在允许登录的用户范围内。用 `whoami` 查看该账号的短名称。[苹果远程登录指南](https://support.apple.com/guide/mac-help/allow-a-remote-computer-to-access-your-mac-mchlp1066/mac)
2. 在 Tailscale 应用里查看这台 Mac 的 IPv4 地址。如果 Mac 已经配置了 Tailscale 命令行，也可以运行 `tailscale ip -4`。[Tailscale 地址查询指南](https://tailscale.com/docs/concepts/ip-and-dns-addresses)
3. 在 Mac 本机终端运行下面的命令，记下 `SHA256:...` 和末尾标注的算法。

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

## 2. 在 Windows 验证第一次连接

在 Windows 托盘打开 Tailscale，加入与 Mac 相同的 Tailscale 网络（tailnet）。两台设备都要在线，且 tailnet 策略要允许 Windows 访问 Mac 的 TCP 22 端口。还没装时，按官网步骤安装并登录。[Windows 安装指南](https://tailscale.com/docs/install/windows)

在 **Windows PowerShell** 运行 `ssh -V` 检查客户端。如果提示找不到命令，在 Windows 的「可选功能」中安装 **OpenSSH 客户端**，重新打开 PowerShell 再检查。[微软 OpenSSH 安装指南](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)

替换账号和地址后，试一次普通登录。

```powershell
ssh macuser@100.101.102.103
```

首次连接时，比对提示中的算法和完整指纹，确认与 Mac 本机的结果一致后再输入 `yes`。如果显示其他算法，请先从 Mac 本机取得对应算法的主机指纹。看到密码提示时，输入 Mac 的登录密码。终端通常不显示输入字符，输完直接回车。登录后运行 `hostname` 确认目标，再用 `exit` 回到 Windows。

## 3. 在 Windows 生成公钥并授权

在 **Windows PowerShell** 创建目录，并查看里面的文件。

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.ssh" | Out-Null
Get-ChildItem -Force "$HOME\.ssh"
```

如果下列同名私钥和公钥已经存在，确认是自己的这对学习密钥后，可以跳过生成命令。若已有文件的来源不明或缺少配对文件，先选一个新文件名，并同步调整后续命令与配置。

```powershell
ssh-keygen -t ed25519 -f "$HOME\.ssh\id_ed25519_work_enter_mac_studio" -C "windows-to-mac-studio"
```

按提示给私钥设置口令。生成后，运行以下命令并复制以 `ssh-ed25519` 开头的完整一行。

```powershell
Get-Content -LiteralPath "$HOME\.ssh\id_ed25519_work_enter_mac_studio.pub"
```

把这行公钥交给帮你配置 Mac 的人，请对方加到目标账号的 `~/.ssh/authorized_keys`。带 `.pub` 的文件是可以交付的公钥，无后缀的私钥和私钥口令留在 Windows。自行授权时，可在步骤 2 的密码会话中，按第 03 篇的 Windows 小节在 Mac 上另起一行追加公钥，保留已有授权。[第 03 篇的授权步骤](03-key-authentication.md#选学-windows-用自己的公钥登录家里-mac)

## 4. 在 Windows 设置别名

以下命令在配置文件不存在时创建它，再用记事本打开它。

```powershell
$configPath = Join-Path $HOME '.ssh\config'
if (-not (Test-Path -LiteralPath $configPath)) {
    New-Item -ItemType File -Path $configPath | Out-Null
}
notepad.exe $configPath
```

在记事本里加入下面的配置，替换 `HostName` 和 `User`。如果有同名 `Host` 块，编辑原块即可。如果已有通用的 `Host *` 块，把这个专用块放在它前面。保存到原文件，文件名为 `config`，没有 `.txt` 后缀。

```sshconfig
Host work-enter-mac-studio
    HostName 100.101.102.103
    User macuser
    IdentityFile ~/.ssh/id_ed25519_work_enter_mac_studio
    IdentitiesOnly yes
```

运行 `ssh -G work-enter-mac-studio` 可以查看生效配置。看输出里的 `hostname`、`user` 和 `identityfile` 是否匹配刚才填的内容。

## 5. 验证公钥登录并日常使用

确认 Mac 已授权 Windows 的公钥后，从 **Windows PowerShell** 只尝试公钥认证。

```powershell
ssh -o PreferredAuthentications=publickey work-enter-mac-studio
```

如果出现 `Enter passphrase for key ...`，输入在 Windows 生成私钥时设置的口令。能在远程会话运行 `hostname` 就说明公钥认证成功。用 `exit` 退出。日常连接只需运行以下命令。

```powershell
ssh work-enter-mac-studio
```

公钥认证省去的是 Mac 账号密码。以后想减少输入私钥口令，可以了解 Windows 的 `ssh-agent` 如何管理本地密钥。[微软 OpenSSH 密钥管理](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement)

| 现象 | 先检查 |
| --- | --- |
| `Connection timed out` 或 `Connection refused` | 检查 Mac 是否在线、目标地址以及远程登录状态，再核对 tailnet 的 TCP 22 访问权限 |
| `Could not resolve hostname work-enter-mac-studio` | 检查 Windows 的 `.ssh/config` 文件名和 `Host` 拼写 |
| `Permission denied (publickey)` | 用 `ssh -G` 核对账号和私钥路径，确认配对的公钥加在 Mac 的正确账号下 |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | 先通过 Mac 本机核对新的主机指纹与变更原因 |

遇到其他报错可查第 08 篇。[排错与命令速查](08-troubleshooting.md)
