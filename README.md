# WebStack Deploy

Debian 12 / 13 网站部署脚本：Nginx + Let's Encrypt 证书，支持静态网站、PHP 网站和反向代理。不安装数据库。

## 快速开始

以 root 登录服务器后执行：

```bash
wget -O deploy.sh https://raw.githubusercontent.com/Xrotor-dev/webstack-deploy/main/deploy.sh && bash deploy.sh
```

没有 wget 时：

```bash
curl -fsSL -o deploy.sh https://raw.githubusercontent.com/Xrotor-dev/webstack-deploy/main/deploy.sh && bash deploy.sh
```

- 系统：Debian 12 或 13，使用 root 运行
- 公网可以访问服务器的 80 和 443 端口
- 添加网站前，域名已解析到服务器

## 初始化

首次运行时询问：Swap 大小、Let's Encrypt 邮箱（可留空）、是否立即添加网站。确认后：

- 安装 Nginx、Certbot，写入公共配置和默认站点，开启证书自动续签
- 安装 `deploy` 管理命令
- UFW 已启用时放行 80、443
- 系统已安装 Fail2ban 时，启用 Nginx 扫描防护

Swap 建议值：内存不超过 4 GB 且磁盘可用空间不少于 3 GB 时为 1024 MB，其余情况不创建；已有 Swap 时跳过。

## 添加网站

```bash
deploy              # 交互添加
deploy example.com  # 直接指定域名
```

| 类型 | 说明 |
| --- | --- |
| 静态网站 | HTML、CSS、JS、图片等文件 |
| PHP 网站 | PHP-FPM（来自 packages.sury.org 的最新 PHP 8.x）；不存在的路径交给 `index.php` |
| 反向代理 | 转发到本机端口（例如 `3000`），支持 WebSocket |

- 可以直接粘贴网址，自动去掉 `https://` 和路径；中文域名请填 Punycode（`xn--` 开头）
- 主域名默认同时配置 `www` 并跳转到主域名
- 申请证书前检查 A / AAAA 记录；使用 CDN 代理时 IP 不一致是正常的
- 网站目录默认为 `/var/www/域名`，属于 `www-data`
- PHP 需要写入文件时执行 `chown -R www-data:www-data /var/www/域名`
- 重新添加同一域名会覆盖 Nginx 配置（覆盖前自动备份），已有证书继续使用

Nginx 默认设置：拒绝直接用 IP 或未添加的域名访问；禁止访问隐藏文件（如 `.git`、`.env`）；只启用 TLS 1.2 / 1.3。

## 管理命令

| 命令 | 说明 |
| --- | --- |
| `deploy` | 添加网站 |
| `deploy list` | 列出网站和证书到期时间 |
| `deploy remove example.com` | 删除网站的 Nginx 配置和证书（网站文件保留） |
| `deploy status` | 查看服务状态 |
| `deploy init` | 重新初始化（修改 Swap、邮箱等），已添加的网站不受影响 |
| `deploy update` | 更新到最新版本 |

## 非交互使用

设置 `ASSUME_YES=1` 后不再提问，使用默认值或环境变量并自动确认。

```bash
ASSUME_YES=1 DOMAIN=example.com SITE_TYPE=php bash deploy.sh
ASSUME_YES=1 SITE_TYPE=proxy PROXY_TARGET=3000 deploy app.example.com
```

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `ASSUME_YES` | `0` | `1`：不提问，自动确认 |
| `DOMAIN` | 无 | 网站域名 |
| `SITE_TYPE` | `static` | `static`、`php` 或 `proxy` |
| `WITH_WWW` | 主域名 `1`，子域名 `0` | 是否同时配置 `www` |
| `PROXY_TARGET` | 无 | 反向代理后端：端口或 `IP:端口` |
| `WEBROOT` | `/var/www/域名` | 网站目录 |
| `PHP_VERSION` | 最新的 8.x | 指定 PHP 版本，例如 `8.3` |
| `PHP_EXTENSIONS` | 无 | 额外的 PHP 扩展，例如 `mysql redis` |
| `LE_EMAIL` | 空 | Let's Encrypt 邮箱 |
| `LE_STAGING` | `0` | `1`：使用测试证书 |
| `REQUIRE_DNS_MATCH` | `0` | `1`：DNS 检查不通过时退出 |
| `RUN_RENEW_DRY_RUN` | `0` | `1`：添加网站后测试一次续签 |
| `SWAP_SIZE` | 自动建议 | `0` 不创建；数字为 MB，也可写 `2G` |
| `SWAPFILE` / `SWAPPINESS` | `/swapfile` / `10` | Swap 文件路径与 `vm.swappiness` |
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
| Fail2ban（Nginx 扫描防护） | `/etc/fail2ban/jail.d/99-webstack.local` |
| 配置备份 | `/var/lib/webstack-deploy/backup` |
| 脚本配置 / 日志 | `/etc/webstack-deploy/config`、`/var/log/webstack-deploy.log` |
| 管理命令 | `/usr/local/bin/deploy` |

## 常见问题

**证书申请失败**：脚本会撤销本次 Nginx 改动。检查域名是否已解析到本服务器、80 端口是否放行、CDN 是否强制跳转 HTTPS。详细日志：`/var/log/letsencrypt/letsencrypt.log`。

**访问网站显示 403 / 502**：403 表示网站目录为空；502 表示反向代理的后端没有运行，或 PHP-FPM 异常（`deploy status` 查看）。

## 卸载

```bash
deploy remove example.com   # 逐个删除网站（证书一并删除，网站文件保留）
rm -f /usr/local/bin/deploy /root/www /etc/fail2ban/jail.d/99-webstack.local
systemctl try-reload-or-restart fail2ban
rm -rf /usr/local/lib/webstack-deploy /etc/webstack-deploy /var/lib/webstack-deploy
rm -f /etc/nginx/sites-enabled/webstack-default /etc/nginx/sites-available/webstack-default
rm -f /etc/nginx/snippets/webstack-*.conf /etc/nginx/conf.d/webstack.conf
ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default
nginx -t && systemctl reload nginx
```

软件包（Nginx、Certbot、PHP）不会卸载。
