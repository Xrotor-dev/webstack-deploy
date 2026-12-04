# WebStack Deploy

Debian 12 / 13 服务器初始化与网站部署脚本：Nginx + Let's Encrypt 证书，支持静态网站、PHP 网站和反向代理；可选配置 SSH 端口、SSH 密钥登录、Fail2ban 和 Swap。不安装任何数据库服务。

## 快速开始

以 root 登录服务器后执行：

```bash
wget -O deploy.sh https://raw.githubusercontent.com/Xrotor-dev/webstack-deploy/main/deploy.sh && bash deploy.sh
```

没有 `wget` 时改用 `curl`：

```bash
curl -fsSL -o deploy.sh https://raw.githubusercontent.com/Xrotor-dev/webstack-deploy/main/deploy.sh && bash deploy.sh
```

- 系统：Debian 12 或 13，使用 root 运行
- 公网可以访问服务器的 80 和 443 端口（同时检查云服务商的安全组或防火墙）
- 添加网站前，域名已解析到服务器
- 下载时提示证书错误：先执行 `apt-get update && apt-get install -y ca-certificates`，不要用 `--no-check-certificate`

## 初始化

脚本先问完全部设置并显示汇总，确认后才开始修改系统。按回车使用默认值。

1. Swap：内存不超过 4 GB 且磁盘可用空间不少于 3 GB 时建议 1024 MB，其余情况不创建；已有 Swap 时跳过
2. SSH 端口：回车保持不变
3. SSH 登录方式：密钥登录（推荐）或保持现状，见下一节
4. 是否启用 Fail2ban
5. Let's Encrypt 邮箱：可以留空（Let's Encrypt 已不再发送到期提醒，证书会自动续签）
6. 是否立即添加第一个网站

修改 SSH 端口前，请先在服务商控制台的安全组或云防火墙中放行新端口，否则当前连接断开后将无法登录。UFW 已启用时，脚本会自动放行新端口。

## SSH 密钥登录

初始化时选择“密钥登录”，或以后运行 `deploy ssh-key`。流程：

1. 写入公钥：由服务器生成（脚本提供下载私钥的命令），或粘贴本地已有的 `.pub` 公钥
2. 在本地电脑打开新的终端窗口，按脚本给出的命令测试密钥登录
3. 脚本在系统日志中按密钥指纹确认登录成功
4. 关闭密码登录（`PermitRootLogin prohibit-password`、`PasswordAuthentication no`），再用 `sshd -T` 和本机连接复查

安全措施：

- 关闭密码登录前，任何一步放弃、出错或中断（Ctrl+C、SSH 断开），都会恢复原来的登录方式，并移除本次添加的公钥
- 服务器生成的私钥在验证成功或放弃后立即删除
- 测试期间，当前 IP 不会被 Fail2ban 封禁
- 只接受 `.pub` 公钥；拒绝私钥、DSA 和小于 2048 位的 RSA 密钥
- 关闭密码登录后，root 密码仍可用于服务商控制台的 VNC 登录

完成后，脚本会给出本地 SSH 配置，之后用别名登录（默认是服务器 IP，点号换成下划线）：

```bash
ssh 203_0_113_10
```

私钥丢失时：通过服务商控制台的 VNC 用 root 密码登录，运行 `deploy ssh-key` 重新设置（选择服务器生成密钥时，会临时允许密码登录以便下载私钥，完成后自动关闭）。

## 添加网站

```bash
deploy              # 交互添加
deploy example.com  # 直接指定域名
```

| 类型 | 说明 |
| --- | --- |
| 静态网站 | HTML、CSS、JS、图片等文件 |
| PHP 网站 | PHP-FPM（最新的 PHP 8.x，来自 packages.sury.org）；不存在的路径交给 `index.php`，可直接用于 WordPress、Laravel |
| 反向代理 | 转发到本机端口（例如 `3000`），支持 WebSocket |

- 可以直接粘贴网址，脚本会自动去掉 `https://` 和路径；中文域名请填 Punycode（`xn--` 开头）
- 主域名默认同时配置 `www` 并跳转到主域名
- 申请证书前检查 A / AAAA 记录；使用 CDN 代理时 IP 不一致是正常的，可以继续
- 网站目录默认为 `/var/www/域名`，属于 `www-data`；WinSCP 可通过 `/root/www` 进入
- 以 root 上传的文件属于 root，PHP 需要写入时执行 `chown -R www-data:www-data /var/www/域名`
- 重新添加同一域名会覆盖 Nginx 配置，旧配置自动备份；已有证书继续使用

## 管理命令

| 命令 | 说明 |
| --- | --- |
| `deploy` | 添加网站 |
| `deploy list` | 列出网站和证书到期时间 |
| `deploy remove example.com` | 删除网站的 Nginx 配置和证书（网站文件保留） |
| `deploy status` | 查看 Nginx、PHP-FPM、Fail2ban、证书续签、SSH 和 Swap 状态 |
| `deploy ssh-port 22222` | 修改 SSH 端口 |
| `deploy ssh-key` | 设置 SSH 密钥登录 |
| `deploy init` | 重新初始化（修改 Swap、SSH、Fail2ban、邮箱等），已添加的网站不受影响 |
| `deploy update` | 更新到最新版本 |
| `deploy help` | 显示帮助 |

`deploy` 命令名已被其他程序占用时，改为安装 `webstack-deploy`，用法相同。

## Fail2ban

SSH 规则随登录方式自动调整，重复违规时封禁时长翻倍：

| 登录方式 | SSH 规则 |
| --- | --- |
| 允许密码登录 | 1 小时内失败 3 次，封禁 1 天，最长 4 周 |
| 仅密钥登录 | 10 分钟内失败 5 次，封禁 1 小时，最长 1 周 |

另启用 Nginx 扫描防护（10 分钟内 10 次，封禁 1 小时）。封禁通过 nftables 执行。有固定 IP 时可以加入白名单：`FAIL2BAN_IGNOREIP=你的IP deploy init`。

## 非交互使用

设置 `ASSUME_YES=1` 后不再提问，使用默认值或环境变量并自动确认。没有终端时（cron、cloud-init）同样使用默认值，但修改 SSH 端口、覆盖或删除网站必须设置 `ASSUME_YES=1`。非交互模式下不会关闭密码登录（需要在终端中验证），`SSH_PUBKEY` 只会写入公钥。

```bash
# 初始化并添加 PHP 网站
ASSUME_YES=1 DOMAIN=example.com SITE_TYPE=php bash deploy.sh

# 初始化，修改 SSH 端口并写入公钥（请先在云防火墙放行端口）
ASSUME_YES=1 ADD_FIRST_SITE=0 SSH_PORT=22222 SSH_PUBKEY="ssh-ed25519 AAAA... me@pc" bash deploy.sh

# 添加反向代理网站
ASSUME_YES=1 SITE_TYPE=proxy PROXY_TARGET=3000 deploy app.example.com
```

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `ASSUME_YES` | `0` | `1`：不提问，自动确认 |
| `DOMAIN` | 无 | 网站域名 |
| `SITE_TYPE` | `static` | `static`、`php` 或 `proxy` |
| `WITH_WWW` | 主域名 `1`，子域名 `0` | 是否同时配置 `www` |
| `PROXY_TARGET` | 无 | 反向代理后端：端口或 `IP:端口` |
| `WEBROOT` | `/var/www/域名` | 网站目录（Laravel 可设为 `/var/www/域名/public`） |
| `PHP_VERSION` | 最新的 8.x | 指定 PHP 版本，例如 `8.3` |
| `PHP_EXTENSIONS` | 无 | 额外的 PHP 扩展，例如 `mysql redis` |
| `LE_EMAIL` | 空 | Let's Encrypt 邮箱 |
| `LE_STAGING` | `0` | `1`：使用测试证书，排查问题时不消耗申请次数 |
| `REQUIRE_DNS_MATCH` | `0` | `1`：DNS 检查不通过时退出 |
| `RUN_RENEW_DRY_RUN` | `0` | `1`：添加网站后测试一次续签 |
| `SWAP_SIZE` | 自动建议 | `0` 不创建；数字为 MB，也可写 `2G` |
| `SWAPFILE` / `SWAPPINESS` | `/swapfile` / `10` | Swap 文件路径与 `vm.swappiness` |
| `SSH_PORT` | 当前端口 | 新的 SSH 端口 |
| `SSH_PUBKEY` | 无 | 写入 root 的公钥（整行 `.pub` 内容） |
| `ENABLE_FAIL2BAN` | `1` | 是否启用 Fail2ban |
| `FAIL2BAN_IGNOREIP` | 无 | Fail2ban 白名单，逗号分隔 |
| `ADD_FIRST_SITE` | `auto` | 初始化后是否添加网站：`auto`、`1`、`0` |
| `WWW_SHORTCUT` | `1` | 是否创建 `/root/www` 快捷入口 |
| `ALLOW_UNSUPPORTED` | `0` | `1`：允许在 Debian 12 / 13 以外的系统运行 |
| `UPDATE_URL` | GitHub `main` | `deploy update` 的下载地址 |
| `NO_COLOR` | 无 | 关闭彩色输出 |

## 文件位置

| 用途 | 路径 |
| --- | --- |
| 网站目录 | `/var/www/域名` |
| 网站 Nginx 配置 | `/etc/nginx/sites-available/域名` |
| 证书 | `/etc/letsencrypt/live/域名/` |
| SSH 端口 / 登录方式 | `/etc/ssh/sshd_config.d/00-webstack-port.conf`、`00-webstack-auth.conf` |
| Fail2ban | `/etc/fail2ban/jail.d/99-webstack.local`、`/etc/fail2ban/fail2ban.d/99-webstack.local` |
| 配置备份 | `/var/lib/webstack-deploy/backup` |
| 脚本配置 / 日志 | `/etc/webstack-deploy/config`、`/var/log/webstack-deploy.log` |
| 管理命令 | `/usr/local/bin/deploy` |

## 常见问题

**证书申请失败**：脚本会撤销本次 Nginx 改动。检查域名是否已解析到本服务器、80 端口是否放行、CDN 是否强制跳转 HTTPS（可暂时关闭代理）。详细日志：`/var/log/letsencrypt/letsencrypt.log`。

**访问网站显示 403 / 502**：403 表示网站目录为空；502 表示反向代理的后端没有运行，或 PHP-FPM 异常（`deploy status` 查看）。

**修改端口或关闭密码登录后无法登录**：先确认命令带了新端口、云防火墙已放行。仍无法登录时，通过服务商控制台的 VNC 登录，按需执行：

```bash
rm -f /etc/ssh/sshd_config.d/00-webstack-port.conf   # 恢复默认端口 22
rm -f /etc/ssh/sshd_config.d/00-webstack-auth.conf   # 恢复系统默认的登录方式
systemctl restart ssh
```

**自己的 IP 被 Fail2ban 封禁**：换一个网络（例如手机热点）登录，执行 `fail2ban-client set sshd unbanip 你的IP`。

## 卸载

```bash
deploy remove example.com   # 逐个删除网站（证书一并删除，网站文件保留）
rm -f /usr/local/bin/deploy /etc/fail2ban/jail.d/99-webstack.local /etc/fail2ban/fail2ban.d/99-webstack.local
rm -rf /usr/local/lib/webstack-deploy /etc/webstack-deploy /var/lib/webstack-deploy
rm -f /etc/nginx/sites-enabled/webstack-default /etc/nginx/sites-available/webstack-default
rm -f /etc/nginx/snippets/webstack-*.conf /etc/nginx/conf.d/webstack.conf
ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default
nginx -t && systemctl reload nginx
systemctl restart fail2ban  # 启用了 Fail2ban 时执行
```

SSH 端口和登录方式不会随卸载改变，需要时按上面“无法登录”一节的命令恢复。软件包（Nginx、Certbot、Fail2ban、PHP）不会卸载。

## 许可证

[MIT](LICENSE)
