---
layout: post
title: "从零搭建自己的个人网站：阿里云轻量服务器 + 1Panel + OpenResty 保姆级实战"
date: 2026-12-21
categories: [Linux, GitHubPage]
tags: [阿里云, 1Panel, Docker, OpenResty, HTTPS, 个人网站]
---

![从零搭建属于自己的个人网站](/assets/img/personal-site-guide/00-cover.png)

以前我把技术笔记放在 GitHub Pages 上。它很适合管理 Markdown 文章，但当我想拥有一个可以自行设计的个人主页、展示项目、部署自己做的小应用时，我希望有一台真正由自己管理的服务器。

于是我租了一台阿里云轻量应用服务器，从远程登录、使用预装的 1Panel 和部署 OpenResty，到上传静态网站、配置 HTTPS，最后实现原有 GitHub 技术博客的自动同步。

这篇文章记录整个过程，也记录我踩过的坑。**如果你是第一次搭建个人网站，只需要完成前八节；第九节的 GitHub 博客副本完全选做。** 即使没有 GitHub 账号，也能搭出一个属于自己的网站。

> 本文基于 2026 年 12 月的真实搭建经历整理。涉及账号、实例 ID、真实服务器 IP、证书私钥等信息均不公开；所有终端示例和配图均已脱敏。配图为原创示意图，不是 1Panel 官方界面的截图。版本、购买套餐、页面字段和网络环境可能不同，请以实际控制台与官方文档为准。

## 目录

- 01. 先理解个人网站是怎么运行的
- 02. 如何选购云服务器、选择系统与镜像
- 03. 远程连接服务器、了解公网 IP
- 04. 登录 1Panel、检查 Docker、安装 OpenResty
- 05. 创建静态网站与上传第一张网页
- 06. 配置域名、HTTP 和 HTTPS
- 07. 我遇到的真实问题与排错
- 08. 网站上线后的维护与扩展
- 09. 选做：保留原 GitHub Pages，并同步技术博客副本
- 10. 上线检查清单与参考资料

## 01. 先理解：一个个人网站究竟需要什么？

![网站服务架构](/assets/img/personal-site-guide/01-architecture.png)

最简单的个人网站并不需要后端，更不需要立刻安装数据库。

| 名称 | 作用 | 通俗理解 |
| --- | --- | --- |
| 云服务器 | 全天运行的远程计算机 | 网站的家 |
| Linux | 服务器操作系统 | 这台电脑的基础环境 |
| 1Panel | 网页化服务器运维工具 | 控制台 |
| Docker | 用容器运行、隔离应用 | 应用的独立运行环境 |
| OpenResty | 基于 Nginx 的 Web 服务平台 | 把网页文件送给访客 |
| HTML / CSS / JavaScript | 网页内容、样式、交互 | 房间里的内容与装饰 |
| 域名 / DNS | 将易记名字指向服务器 | 门牌地址 |
| HTTPS | 加密浏览器与站点的连接，并验证服务器身份 | 安全连接 |

当访问者在浏览器输入网站地址时，OpenResty 接收请求，找到对应文件，再返回给浏览器。1Panel 是我作为管理员管理服务器的工具，不是访客浏览主页所必须的服务入口。

对于个人简介、简历、作品集、纯前端小工具，采用静态部署就足够了。以后做需要存数据或登录的应用，再单独部署后端、数据库即可。

## 02. 如何选购云服务器？

### 2.1 轻量应用服务器还是 ECS？

我选的是阿里云轻量应用服务器。轻量服务器将计算、系统盘、公网资源等打包，管理界面也比较直接，适合从个人静态网站和小型 Web 应用起步。ECS 更适合需要灵活网络、更多规格或复杂业务的场景。

![实际选购配置与建议](/assets/img/personal-site-guide/02-purchase.png)

这是我的实际环境：

| 项目 | 我的配置 | 第一次购买建议 |
| --- | --- | --- |
| 地域 | 广州 | 优先接近主要访客 |
| CPU | 2 核 | 2 核起步 |
| 内存 | 约 1 GiB（系统显示 896 MiB） | 若要运行 1Panel 和 Docker，建议 2 GiB 起 |
| 系统盘 | 30 GiB | 30–40 GiB 起，按资源量增加 |
| 系统 | Alibaba Cloud Linux 3 | 选择仍受支持、熟悉的 Linux |
| 应用镜像 | 1Panel | 新手推荐带面板的应用镜像 |

我的服务器用来跑低流量静态网站可以正常工作，但 1 GiB 的内存余量比较小。如果后续同时运行数据库、Java、复杂 Python 服务或大型构建任务，应考虑扩容，而不是把所有服务塞在同一台低配机器中。Swap 是缓冲，不是物理内存的替代品。

**不要只比较首购价格。** 同时查看续费价、带宽峰值、实际流量包、超量费用、磁盘容量、备份费用以及升级方式。套餐经常变化，本文不列已经失去时效的促销价。

### 2.2 地域、域名与备案

广州服务器是我的选择，不代表所有读者都应该照搬。地域一般应尽可能贴近主要访问者，同时考虑网络连通性及运维要求。

特别注意：中国内地服务器对外提供网站服务前，应按规定完成 ICP 备案。阿里云的相关资源购买时长等也有备案资格要求；请在购买前查看[创建轻量应用服务器](https://help.aliyun.com/zh/simple-application-server/user-guide/create-a-server)和[使用须知](https://help.aliyun.com/zh/simple-application-server/product-overview/usage-notes)。公网 IP 测试、没有域名或没有 HTTPS，都不意味着可以绕过备案要求。未完成适用备案时，只进行受限测试，不对公众提供站点服务。

正式上线建议使用自己注册的域名，同时按实际情况办理相关手续。境外地域请查阅所在地与服务商的要求，不能仅凭服务器位置判断所有法律义务。

### 2.3 什么是系统镜像、应用镜像？

很多新手会卡在购买界面的“选择镜像”。

- **系统镜像**：预装 Linux 或 Windows 操作系统。Docker、Web 服务、管理面板需要配置或自行安装，灵活性更高。
- **应用镜像**：操作系统加上特定应用及运行环境。选择 1Panel 应用镜像，可以减少安装面板的步骤。
- **自定义镜像**：根据自己的实例制作，用于复用配置或迁移，并非初次购机的必要选项。

我选了 1Panel 应用镜像，底层仍是 Alibaba Cloud Linux。它不是另一种操作系统；在 Linux 上照样可以执行命令。
如果已经选了系统镜像，不必为了安装面板重新购买服务器。在你确认系统、架构、内存满足要求后，可以按照 [1Panel 官方安装说明](https://docs.fit2cloud.com/1panel/v1/installation/online-installation/) 安装对应版本，避免从不明来源执行一键脚本。

购买步骤：阿里云控制台 → 轻量应用服务器 → 创建服务器 → 选择地域、套餐、镜像、时长 → 核对费用 → 支付 → 等待实例状态变为运行中。

## 03. 第一次连接服务器

### 3.1 首选 Workbench 网页终端

在阿里云轻量应用服务器控制台找到刚创建的实例，点“远程连接”，按页面指引使用 Workbench 登录。它不要求你理解所有 SSH 参数，适合初次使用。管理账号以实例实际提示为准。

如果已经配置好 SSH 密钥或登录凭据，也可以使用 Mac 自带的终端连接：

```bash
# Mac 本地执行。203.0.113.10 为文档保留地址，必须替换成你的服务器公网 IP。
ssh admin@203.0.113.10
```

我使用的是已安装的 Workbench CLI。对于轻量应用服务器，不能仅根据实例 ID 推断地域，因此在我的版本中需要指定 region：

```bash
# 只适用于已经安装并配置该 CLI 的读者，不是必需步骤
workbench connect -i '你的实例ID' --region cn-guangzhou
```

我遇到过两个错误：

| 报错 | 含义 | 处理 |
| --- | --- | --- |
| `--region is required for SWAS instances` | 轻量实例 ID 未包含地域信息 | 指定实例实际地域，例如广州 cn-guangzhou |
| `InvalidAccessKeyId.NotFound` | API 访问凭据不正确或不存在 | 检查 CLI 凭据，不要把实例 ID 当成 AccessKey ID |

**实例 ID、AccessKey ID、AccessKey Secret 是不同的东西。** 网页 Workbench 已经能登录的读者，不需要为本教程额外创建 AccessKey。若使用 API，优先采用最小权限的 RAM 身份或适当的临时凭据，不在教程、聊天、代码仓库、截图中公开密钥。泄露时应立即撤销轮换。

### 3.2 确认系统与资源

进入服务器后，在远程 Linux 终端依次执行：

```bash
cat /etc/os-release   # 操作系统版本
nproc                 # CPU 核数
free -h               # 内存与 Swap
df -h                 # 磁盘用量
uname -m              # CPU 架构
```

我的结果为 Alibaba Cloud Linux 3、2 核 CPU、896 MiB 可见内存、2 GiB Swap、30 GiB 系统盘。以后遇到容器、软件安装或构建异常，这些信息是重要线索。

### 3.3 分清公网 IP、内网 IP、Mac IP

![公网 IP、内网 IP 与端口的区别](/assets/img/personal-site-guide/03-network.png)

获取服务器内网地址，可以在服务器执行：

```bash
ip -br addr
hostname -I
```

服务器公网 IP 则在阿里云实例详情中查看；云平台的网络映射可能导致公网 IP 不直接出现在网卡输出里。

如果想查询 Mac 的局域网地址，在 **Mac 本地终端** 使用：

```bash
ipconfig getifaddr en0
```

en0 不一定是当前联网网卡；若无输出，可从 Mac 网络设置查看实际接口。Mac 的 Wi-Fi 局域网 IP 不等于服务器公网 IP，也不等于互联网看到的出口公网 IP。

面板提示 `http://$LOCAL_IP:8090/安全入口` 时，`$LOCAL_IP` 是待替换的地址占位，不是要原样输入浏览器的文字。8090 只是我这次使用的端口示例。

## 04. 登录 1Panel，安装 OpenResty

### 4.1 检查面板有没有安装

由于我选择了 1Panel 应用镜像，先检查它是否已经在运行，而不是重复安装：

```bash
sudo 1pctl status
sudo 1pctl version
sudo 1pctl user-info
```

如果状态为 `active (running)`，说明面板服务已启动。遇到状态输出停在 `(END)`，按 q 返回终端。
`user-info` 会显示敏感的管理访问地址及登录信息，**只在自己终端查看，不要复制到公开文章，也不要上传截图。**

面板开放和网站开放是两回事。

| TCP 端口 | 用途 | 建议访问范围 |
| --- | --- | --- |
| 80 | HTTP 网站访问及部分验证/重定向流程 | 符合上线要求后按需开放 |
| 443 | HTTPS 网站访问 | 符合上线要求后按需开放 |
| 22 | SSH，若实际启用 | 仅允许必要的管理来源 |
| 8090 等实际面板端口 | 1Panel 管理 | 优先 SSH 隧道或受控管理网络；不对所有地址开放 |

检查阿里云轻量应用服务器的防火墙规则及系统防火墙，遵循最小授权；不要把所有端口一键放开，也不要随意关闭防火墙。
如已能用 SSH 安全登录，可通过 Mac 终端创建本地转发（面板端口要换成实际端口）：

```bash
ssh -N -L 18090:127.0.0.1:8090 admin@203.0.113.10
```

保持这条 SSH 会话，在 Mac 浏览器进入 `http://127.0.0.1:18090/你的安全入口`（若面板本身启用 HTTPS，按实际协议及证书使用）。这样无需为面板额外开放公网入站端口。若没有 SSH 登录条件，按厂商指引设置管理员出口 IP 白名单，并安全启用面板 HTTPS；不要通过公开 HTTP 提交管理密码。首次进入面板后设置独立强密码、启用合适的访问限制与可用的双因素认证。

### 4.2 为什么要检查 Docker？

1Panel 应用商店中的 OpenResty 通常以容器方式部署。安装了 Docker，并不等于已经有 OpenResty 容器。

```bash
sudo systemctl is-active docker
sudo docker version
sudo docker ps
sudo docker ps -a
sudo docker images
```

- Docker 服务正常，`docker ps` 为空：只是没有运行容器。
- `docker ps -a` 也为空：没有任何已创建容器，可能应用尚未安装或创建失败。
- OpenResty 容器显示 Up：说明容器已经启动，还需继续确认网站服务。

注意不要再额外安装一个监听同样 80/443 端口的 Nginx，否则可能与 OpenResty 冲突。

### 4.3 安装 OpenResty

在 1Panel 的应用商店搜索 OpenResty，选择适合当前面板版本、受支持的稳定版本，点击安装。检查“已安装”以及容器的运行状态。

```bash
sudo docker ps
sudo ss -lntp | grep -E ':(80|443)\b'
```

我在这一步遇到了 Docker Hub 镜像拉取超时，也一度因为镜像加速器配置格式错误导致 Docker 无法启动。后面第七节有具体排查方法。

## 05. 创建第一个个人网站

### 5.1 静态网站还是一键部署？

![静态部署和一键部署对比](/assets/img/personal-site-guide/04-site-type.png)

我的个人网站最初只包含个人介绍、项目展示、浏览器内的小工具和博客列表，全部能够用 HTML、CSS、JavaScript 实现，因此选择静态网站。

如果选择 WordPress、Halo 等带后台的现成应用，可以使用一键部署；两种方式并没有绝对优劣，主要取决于是否需要服务器端业务功能。

进入 1Panel → 网站 → 创建网站（如果界面提示先安装 OpenResty，就先在应用商店安装）：

![创建静态网站字段示意](/assets/img/personal-site-guide/10-create-site.png)

| 字段 | 填写示例 |
| --- | --- |
| 网站类型 | 静态网站 |
| 主域名 | 自己的域名；受限测试也可用真实服务器公网 IP（若版本支持） |
| 代号 | homepage |
| HTTP 端口 | 80（或测试使用实际端口） |
| 创建 FTP | 不勾选，1Panel 文件管理足够 |
| 创建数据库 | 不勾选，纯静态网站不需要 |
| HTTPS | 先确认 HTTP 成功，再单独配置 |

若使用真实域名，先按第六节处理 DNS。不同版本的 1Panel 表单可能将“主域名”和端口合并填写，或要求从站点配置页启用 HTTPS。

### 5.2 不用买模板，先让第一张网页跑起来

在 Mac 新建一个文件夹，例如 `my-website`，用任意纯文本编辑器建立 `index.html`，粘贴下面这一份最小可运行的个人主页。它不引用第三方资源，手机与电脑都能打开：

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>我的个人主页</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0; color: #25232b; background: #faf8fc;
      font: 17px/1.8 system-ui, -apple-system, sans-serif;
    }
    main { width: min(820px, calc(100% - 40px)); margin: 60px auto; }
    h1 { font-size: clamp(32px, 6vw, 56px); line-height: 1.2; }
    h1 span, a { color: #7052a0; }
    section { border-top: 1px solid #ded8e7; padding: 24px 0; }
    footer { color: #716a78; padding: 20px 0; }
  </style>
</head>
<body>
  <main>
    <p>ABOUT ME</p>
    <h1>你好，我是 <span>你的名字。</span></h1>
    <p>在这里介绍自己的经历、兴趣与正在做的事。</p>
    <section><h2>项目与实践</h2><p>在这里展示你的作品。</p></section>
    <section><h2>应用中心</h2><p>在这里添加自研小应用的入口。</p></section>
    <section><h2>技术博客</h2><p>在这里写文章，或链接到已有博客。</p></section>
    <footer>© 我的个人网站</footer>
  </main>
</body>
</html>
```

保存为 UTF-8。双击 HTML 即可本地预览；也可以直接下载[示例 index.html](/assets/downloads/personal-site-guide/index.html)。

如果已经有设计好的项目，例如 Vite 或 React 项目，按照它的构建说明生成 dist/ 或 build/，上传**已构建的静态文件**，而不是把 node_modules、源码配置、.env 或整个 Git 仓库放进公网目录。单页应用还可能需要正确的路由回退规则；本文示例不需要。

![个人主页布局示意](/assets/img/personal-site-guide/11-homepage.png)

我自己的第二版主页最后采用了极简淡紫、粉、灰、黑、白配色，保留个人介绍、项目、应用中心、技术博客、深浅色切换。上图是设计示意，不是线上截图。没有虚假的实时服务器监控内容。

### 5.3 将文件上传至 1Panel

回到面板，进入网站 → homepage → 网站目录或文件管理，记下真实网站根路径。
以我这次的 1Panel v1 部署结构为例：

```text
/opt/1panel/apps/openresty/openresty/www/sites/homepage/index/
```

路径随版本、安装位置和站点代号改变。实际部署前可在服务器终端检查：

```bash
sudo find /opt/1panel -type d -path '*/sites/homepage/index'
```

如果你的安装目录不是 /opt/1panel，则在面板中查找，不要盲目复制上面的绝对路径。

上传顺序：

1. 如已有网站，先将现有站点备份至非公网目录。
2. 点击文件管理的“上传”，选择 index.html 或静态压缩包。
3. 如果上传 ZIP，解压并确认首页直接位于配置的网站根目录。
4. 检查默认文档包含 index.html；不要把同步脚本、Git 缓存、备份压缩包留在公开根目录。
5. 用浏览器访问实际网站地址，看到自己的页面就说明静态部署已经跑通。

![正确与错误的解压结构对照](/assets/img/personal-site-guide/05-directory.png)

例如我的完整静态站点是：

```text
homepage/
└── index/              # Web Root
    ├── index.html
    ├── assets/
    │   ├── style.css
    │   └── main.js
    └── blog/
```

最常见的新手错误是将压缩包保留的外层目录也上传进去，导致真正的首页变成 index/website-static/index.html，而站点默认读取 index/index.html。

先验证 Web 服务本机正常，再验证实际网络：

```bash
# 服务器 Linux 终端；将文档 IP 替换为真实站点的 Host。
curl -I -H 'Host: 203.0.113.10' http://127.0.0.1/
```

在服务器本机正常、外部浏览器异常时，核对实际监听、云防火墙、系统防火墙、DNS 以及合规访问条件，不必先重装容器。

**到这里，已经拥有了可运行的个人网站。** 后面的博客同步与网站能否运行没有关系。

## 06. 从 HTTP 到 HTTPS

### 6.1 用域名访问（推荐公开站点使用）

如果准备长期运营，应注册自己的域名，按适用要求完成备案等手续后，在域名的 DNS 管理界面新增 A 记录，将域名指向服务器公网 IPv4 地址。

| 记录类型 | 主机记录 | 记录值（文档示例） |
| --- | --- | --- |
| A | @ | 203.0.113.10 |
| A | www（若需要） | 203.0.113.10 |

请替换成自己的真实域名与地址。只有在实际有 IPv6 地址且正确配置服务时才设置 AAAA 记录。

```bash
# 在 Mac 终端检查解析（example.com 为示例，替换为实际域名）。
dig +short example.com A
```

DNS 指向正确还不够；在 1Panel 网站配置中将真实域名绑定到站点，否则服务器可能返回默认页面。

### 6.2 为什么 HTTP 可以访问，HTTPS 却不行？

HTTPS 不只是开放 443 端口。还需要 OpenResty 配置了匹配的网站证书及私钥、客户端能完成 TLS 握手、证书的身份与访问地址匹配，并且信任证书链。

正式公开网站的一般方法：

1. 确认域名通过 DNS 指向服务器，HTTP 或 DNS 验证满足申请要求。
2. 在 1Panel → 网站 → 证书中，使用面板支持的 ACME 账户申请受浏览器信任的证书（例如 Let's Encrypt）。
3. 回到站点配置 → HTTPS → 启用 HTTPS → 选择匹配该域名的证书 → 保存。
4. 确认 443 端口开放、证书验证成功后，再启用 HTTP 到 HTTPS 的重定向。
5. 设置自动续签并定期验证其状态。失败时及时处理，不要等到证书过期。

若使用已有 SSL 证书，面板支持上传匹配的证书链（通常 fullchain.pem）和私钥（通常 privkey.pem）。**私钥永远不公开上传到 GitHub、网页目录或社媒。**

### 6.3 暂时没有域名，只想用 IP 怎么办？

我的早期测试就是直接访问 IP，并尝试在 1Panel 通过自签证书体系签发站点证书。

要理解两个概念：

- **1Panel 默认的自签证书颁发机构（CA）**可以签发供内部测试使用的证书，但不是所有浏览器默认信任的互联网 CA。
- **公信证书**由受客户端信任的机构签发，用于正常的公共访问，证书必须与请求的域名或 IP 匹配。

对于只在自己设备测试 IP，证书的 SAN 必须包含该公网 IP（类型为 IP Address）。在确实确认 CA 来源和指纹、安全保管其私钥的前提下，可在自己的 Mac 钥匙串访问中导入 **公开 CA 根证书**（不是 CA 私钥），并按需设置该证书的 SSL 信任；不应要求普通访客安装或信任你的私有 CA。更稳妥的方式是使用独立测试信任库，例如 curl 的 `--cacert`，也避免扩大系统信任范围。测试结束后可移除专用测试信任。

截至本文整理日期，Let's Encrypt 已提供有效期约六天的 IP 地址证书，但需要支持相应 ACME 能力的客户端并可靠自动续期，不能假定旧版 1Panel 已支持一键申请。对长期公开个人网站而言，域名配合受信任证书通常更易维护。

![HTTPS 分层排查](/assets/img/personal-site-guide/06-https.png)

**不建议因为浏览器显示不安全，就关闭证书验证。** HTTPS 加密和信任是不同要求，正常公开站点应同时满足两者。

## 07. 我遇到的实际问题：先定位，再修改

![常见故障定位图](/assets/img/personal-site-guide/09-troubleshooting.png)

### 7.1 Docker 镜像一直拉不下来，是防火墙问题吗？

当时我以为 OpenResty 安装好了，但执行 `sudo docker ps -a` 得到空列表。继续看日志：

```bash
sudo journalctl -u docker -n 30 --no-pager -l
curl -I --connect-timeout 10 --max-time 20 https://registry-1.docker.io/v2/
```

真实报错的典型部分：

```text
GET https://registry-1.docker.io/v2/ ...
Client.Timeout exceeded while awaiting headers
curl: (28) Connection timed out
```

这类错误首先说明服务器对镜像仓库的连接或响应超时，并不能证明是自己网站的入站防火墙有问题。
如果请求返回 HTTP 401 Unauthorized，反而说明已经连接到这个需要鉴权的 API 端点（但不代表整个拉取流程都一定可用）。

排查顺序：

1. 检查 Docker 是否运行、DNS 和服务器出站 HTTPS 是否正常。
2. 确认应用需要的镜像名称、版本以及服务器 CPU 架构。
3. 按[阿里云镜像加速器官方说明](https://help.aliyun.com/zh/acr/user-guide/accelerate-the-pulls-of-docker-official-images)使用适用可信的加速方案。镜像加速存在可用范围及限制，不能保证任何镜像都能拉取。
4. 网络长期受限时，可在能正常获取镜像的可信 Docker 环境中下载与服务器架构匹配的官方镜像，用 docker save 导出，再上传至非公网目录后 docker load 导入；核对镜像来源、版本和摘要。
5. 回到 1Panel 重试应用部署，最后用 docker ps 验证真实运行状态。

我配置了阿里云镜像加速器，后来修复了配置并重新部署成功。不过加速器生效后也曾出现 Docker Hub 超时，所以不能把“配置加速器”视为必定解决问题的魔法按钮。

### 7.2 修改配置后 Docker 反而无法启动

我重启 Docker 时看到：

```text
Job for docker.service failed ...
unable to configure the Docker daemon with file /etc/docker/daemon.json:
invalid character 'e' looking for beginning of value
```

这是 JSON 配置格式错误，不是 Docker 坏了。

在有运行中应用时，修改或重启 Docker 可能中断服务。先备份当前配置、选择维护窗口，再修复：

```bash
sudo cp -a /etc/docker/daemon.json /etc/docker/daemon.json.bak
sudo cat /etc/docker/daemon.json
sudo dockerd --validate --config-file=/etc/docker/daemon.json
```

如果文件原本不存在，则不要执行 cp；先确认面板支持的配置方式。示例 JSON 的格式：

```json
{
  "registry-mirrors": [
    "https://YOUR-MIRROR.example.com"
  ]
}
```

这个镜像地址只是占位；不要直接使用。保留 daemon.json 中原有的其他合法设置、使用真实可信的加速地址，并校验 JSON。较旧版本若不支持 dockerd --validate，可先用 `python3 -m json.tool /etc/docker/daemon.json` 检查语法，再参阅该版本官方文档。

我的配置校验返回 `configuration OK` 后，Docker 如果已停止，可执行：

```bash
sudo systemctl reset-failed docker
sudo systemctl start docker
sudo systemctl status docker --no-pager -l
sudo docker info | grep -A 5 'Registry Mirrors'
```

如果 Docker 正常运行但需要载入新配置，按官方支持的方式重载或在维护窗口重启，再检查应用。不要删除 /var/lib/docker 或盲目重建整个环境。

### 7.3 443 在监听，TLS 仍然握手失败

这是我的另一个真实问题：

```text
LISTEN ... 0.0.0.0:443 ... openresty
TLS alert, internal error
cannot load certificate "data:": PEM_read_bio_X509_AUX() failed
```

因为连服务器本机测试也失败，所以不是单纯外网端口没有开放。
以下是我采用的诊断方式：

```bash
sudo ss -lntp | grep ':443'
# 先查清实际容器名；若存在多个 OpenResty 容器，手动选择对应站点的容器。
sudo docker ps
C='你的实际OpenResty容器名'
sudo docker exec "$C" openresty -t
sudo docker exec "$C" openresty -T 2>&1 | \
  grep -E 'listen|server_name|ssl_certificate|ssl_reject_handshake'
sudo docker logs --tail 50 "$C"
```

注意配置输出可能包含敏感路径或内部信息，只在自己的终端查看。测试 IP HTTPS 的 TLS 握手，可以将 IP 指向本机以排除外网因素：

```bash
# 203.0.113.10 为文档地址；替换为正在测试的站点 IP。
curl -vk --connect-timeout 10 \
  --resolve 203.0.113.10:443:127.0.0.1 https://203.0.113.10/
```

我看到一个默认 HTTPS 站点配置使用 `ssl_certificate data:$empty`，日志也证实握手尝试加载空证书。直接访问字面 IP 时，不能依赖客户端发送域名 SNI；TLS 在 HTTP Host 请求头到达前就开始，因此可能落入默认 TLS 站点。
可按当前面板版本核实网站的默认站点设置及 443 对应的有效证书，并优先使用正确绑定域名的受信任证书。若要改变默认站点，先备份并确认不会影响同机其他站点，同一个地址/端口只能有一个默认站点。每次修改通过 openresty -t 检查，再由面板重载。

后来我的 HTTPS 恢复访问。由于没有保留最终配置变更的完整记录，这里不把某个猜测的按钮写成确定的修复方法。重点是区分：
- 端口通不通；
- TLS 是否真的完成握手；
- 证书 SAN、有效期、信任链是否正确。

curl 的 -k 仅用于诊断，不是正常安全访问的方法。公信证书部署完成时，应使用不带 -k 的 curl 或浏览器检查成功。

## 08. 网站上线后怎么维护？

日常更新非常轻量。如果只是修改个人介绍或作品列表，在 Mac 修改并本地预览 index.html / CSS / JavaScript，备份后上传对应文件，不需要重装 OpenResty。

建议养成以下习惯：

| 操作 | 维护方式 |
| --- | --- |
| 网站文件 | 本地保留源码，使用 Git 或其他版本管理 |
| 站点备份 | 备份至非公网目录，并额外保存到独立位置 |
| 系统安全 | 关注系统、Docker、OpenResty、1Panel 安全更新，安排维护时间 |
| 可用空间与内存 | 定期查看 df -h、free -h、容器状态，不随意清空 Docker 数据 |
| 证书 | 验证续签成功、有效期及完整信任链 |
| 域名、服务器购买 | 关注到期与续费价格 |
| 信息安全 | 不公开面板入口、真实凭据、私钥、备份文件或未授权的个人信息 |

未来新增小应用可以有两条路线：纯前端工具直接用静态文件；需要 API、登录、数据库的应用独立运行，在 OpenResty 中配置反向代理，必要的内部端口只在本机或内部网络使用，而不是每个应用都立即向公网开放端口。数据库与管理接口也不应默认公开。

**如果你的目标只是个人主页，到这里就可以结束。** 下面是我因为原本已有 GitHub Pages 技术博客，额外做的内容副本工作。

---

## 09. 选做：同步已有 GitHub Pages 技术博客的副本

### 9.1 为什么我没有重新维护一套博客？

我在 [原 GitHub Pages](https://gwansy.github.io/) 长期积累技术文章，已有 Markdown、分类、日期等内容。如果再在阿里云个人主页手工录入一遍，后续每次修订就需要改两份。

我采用的是**一个内容源，两处独立发布**，不是把 GitHub Pages 的网站整体复制过去，也不是双向同步。

![一份 Markdown，两处独立发布](/assets/img/personal-site-guide/07-sync.png)

- 原 GitHub 仓库 `GwanSY/GwanSY.github.io` 继续作为唯一内容源。
- 原 GitHub Pages 构建及发布方式不改。
- 阿里云个人网站只拉取 GitHub 仓库中的 `_posts/` Markdown 和文章引用的仓库图片，将它们生成自己的静态 HTML、分类和全文搜索索引。
- 1Panel 定期检查仓库，检测到新提交才重新构建。
- 如果 GitHub 连接失败或新文章构建失败，保留上一版博客，个人主页照样可用。
- 不使用 GitHub Token，不向 GitHub 反向写入，不增加入站端口，也不需要数据库或常驻同步服务。

如果你已经有博客但不需要本地副本，**在主页添加一个原博客链接就够了，完全不需要下面这些依赖。** 如果想要副本，可以继续阅读。

我自己的方案采用单独的同步组件（源代码不放在 Web Root 里）。为方便读者独立复现，本文提供了一个从该方案抽离的、无历史个人数据的[通用博客副本示例 ZIP](/assets/downloads/personal-site-guide/blog-copy-demo.zip)。它与我的实际 GwanSY 自动同步版并非同一个包，请不要直接覆盖我的已上线站点。通用版适用于可匿名读取、具有 Jekyll _posts 结构的公开 GitHub 用户站，需按自己的仓库配置参数。

### 9.2 安装同步环境

在服务器 **宿主机** 执行，不进入 OpenResty 容器。这是本文选做部分，普通静态网站不需要 Python 或 Pandoc。

```bash
sudo dnf install -y git acl
git --version

# 把下面的仓库 URL 替换为自己的公开仓库。
timeout 30s git ls-remote https://github.com/USER/USER.github.io.git refs/heads/main
```

能够返回 commit SHA 和 refs/heads/main，说明这个分支可以读取。默认分支若不同，应修改对应参数。

我本次成功访问了原 GitHub 仓库，但不是所有地域或所有时间段都有相同的出站连通性。如果失败，应先查网络、DNS 和 GitHub 可达性；不用开放任何新的公网入站端口，也不要关闭 TLS 验证。

我的服务器自带 Python 3.6.8，不能满足新版同步脚本要求。在 Alibaba Cloud Linux 3 中，系统的 dnf 等组件可能依赖旧 Python，**因此不要删除系统自带 Python，也不要强制替换默认 python3。**

```bash
sudo dnf list --available 'python3.11*'
sudo dnf install -y python3.11 python3.11-pip
python3.11 --version
python3.11 -m pip --version

sudo dnf list --available pandoc
# 如果软件源提供合适版本，再安装：
sudo dnf install -y pandoc
pandoc --version
```

Pandoc 建议使用 3.x。若软件源没有合适的版本，按 [Pandoc 官方安装说明](https://pandoc.org/installing.html)获取与 Linux CPU 架构匹配的官方发行包，核对来源与校验信息，再将二进制安装到适当路径。

### 9.3 放好同步程序和网站目录

以公开示例为例，上传 ZIP，解压至非公网目录 `/home/admin/blog-copy-demo/`。文件结构：

```text
/home/admin/blog-copy-demo/     # 不公开
├── sync.py
├── run-sync.sh
├── requirements.txt
├── .venv/                     # Python 3.11 虚拟环境
├── state/                     # Git 缓存、日志（运行时生成）
└── static/                    # 公开示例站点，上传其内部文件
```

在一个独立的测试静态网站中部署 static/ 内的 index.html、assets/ 和 blog/，保留 `assets/blog-sync-ready.txt` 标记。这个标记用于阻止脚本误更新不兼容的站点。不要直接将其他网站根目录传给它。

```bash
cd /home/admin/blog-copy-demo
python3.11 -m venv .venv
.venv/bin/python -m pip install --no-cache-dir -r requirements.txt
.venv/bin/python -c "import yaml; print(yaml.__version__)"
```

这一步我也踩过坑：直接执行 python -m pip install 使用了系统旧 Python 及 pip，提示找不到 PyYAML==6.0.3。直接指定 .venv/bin/python 后解决。若确实是 PyPI 网络或版本索引问题，采用可信的软件源或官方兼容 wheel；不要关闭证书验证。pip 更新提示不代表依赖安装失败。

### 9.4 最小权限与第一次手动同步

下面路径是示例，必须先替换为真实、独立的测试站点根目录。假设同步用户为 admin。先备份，确认标记存在：

```bash
WEBROOT='/实际测试网站根目录'
sudo cat "$WEBROOT/assets/blog-sync-ready.txt"
sudo -u admin test -w "$WEBROOT/assets" && echo assets可写
sudo -u admin test -w "$WEBROOT/blog" && echo blog可写
```

如果目录属于 root 且同步用户无权写入，使用 ACL 仅授权同步需要的目录（不是整台服务器）。确保 assets、blog 及其子目录已从示例静态包部署，父目录允许该用户遍历：

```bash
sudo setfacl -R -m u:admin:rwX "$WEBROOT/assets" "$WEBROOT/blog"
sudo find "$WEBROOT/assets" "$WEBROOT/blog" -type d \
  -exec setfacl -m d:u:admin:rwx {} +
```

父目录不允许遍历时先用 namei -l 检查具体层级再处理；避免 chmod 777，避免让同步脚本以 root 身份运行。不要为了自动同步而给整个 /opt 或 1Panel 配置目录授权。

公开示例首次实际同步（替换 USER、仓库、分支、站点路径）：

```bash
cd /home/admin/blog-copy-demo
/bin/bash ./run-sync.sh \
  --repo https://github.com/USER/USER.github.io.git \
  --pages https://USER.github.io \
  --branch main \
  --webroot "$WEBROOT" \
  --state /home/admin/blog-copy-demo/state
```

示例要求在有写权限的非 root 同步用户身份下执行。首次成功后刷新副本站点，可以看到分类、搜索、HTML 阅读页及最后成功同步时间。原 GitHub Pages 不会被修改。

**我自己的实际 GwanSY 版**使用不同的静态部署包和专用程序，它已将我的仓库写成固定内容源，因此不需传 --repo 或 --pages：

```bash
# 我的站点配置示例，不是通用版参数。
cd /home/admin/gwansy-github-sync
./run-sync.sh \
  --webroot /opt/1panel/apps/openresty/openresty/www/sites/homepage/index \
  --state /home/admin/gwansy-github-sync/state
```

首次手动执行后，终端返回的真实统计（时间与版本标识省略）：

```text
INFO 开始检查 GitHub ... 分支 main
INFO 发布成功：34 篇（读取 36 条，草稿/重复等过滤 2 条），0 个附件
```

这次首次同步确实成功，原有 34 篇文章没有丢失。日志中显示 0 个附件，只表示这一次没有需要复制的仓库内附件，并非声称本次已经验证了线上图片复制功能；图片同步、去重和失败回退在本地测试仓库中进行了验证。以后在 GitHub 推送图文文章时，应再实际检查图片是否成功显示。

同步时缓存只保留在非公开目录；同一 commit 无变化直接跳过，不伪造成功时间。发现新 commit 时，脚本重新构建全部博客，将新版本检查通过后才切换索引。严重损坏、缺图或文章数量异常下降时停止发布；保留上一成功版本以及最近两套旧 release。历史旧版本不是永久备份，也不能作为敏感内容删除手段。复杂 Jekyll 插件、Git LFS、SVG、任意脚本不在示例支持范围；外链图片维持原链接。

### 9.5 使用 1Panel 定时同步

我最终没有采用每五分钟同步。技术笔记不一定需要即时上线，而且我希望减少不必要的请求，最终选择每月 **1 日和 16 日凌晨 3 点**自动同步，急需更新时可以手动执行。

![1Panel 定时同步配置示意](/assets/img/personal-site-guide/08-cron.png)

进入 1Panel → 计划任务 → 创建计划任务。

| 字段 | 配置 |
| --- | --- |
| 任务类型 | Shell 脚本 |
| 名称 | 技术博客副本同步 |
| 周期 | 每月 1 日和 16 日 03:00 |
| Cron（若该版本支持） | 0 3 1,16 * * |
| 在容器中执行 | 不勾选（在宿主机执行） |
| 执行用户 | 非 root 同步用户，例 admin |
| 保留记录 | 例如 10 份，按实际需要 |

如果界面不能添加自定义 Cron，可以添加两个每月执行周期，分别为每月 1 日和每月 16 日；若不支持一个任务多周期，就创建两个任务，脚本相同。服务器计划任务时区以实际设置为准，可使用 `date` 和 `timedatectl` 查看。固定每月两次与严格每隔 15 天略有区别。

我实际部署的 GwanSY 版计划任务脚本如下（面板默认为 root 执行时，切换到 admin）：

```bash
#!/bin/bash
set -e

cd /home/admin/gwansy-github-sync
/usr/sbin/runuser -u admin -- \
  /bin/bash /home/admin/gwansy-github-sync/run-sync.sh \
  --webroot /opt/1panel/apps/openresty/openresty/www/sites/homepage/index \
  --state /home/admin/gwansy-github-sync/state
```

如果任务能够直接选择 admin 用户，去掉 runuser 前缀即可；通用版读者改用自己的完整命令及仓库参数。执行前确认 runuser 的实际路径（command -v runuser）、目录和账号是否正确。

保存任务，点击立即执行或执行，查看返回日志；同一提交出现“跳过构建”属于正常。我的日志可在非公网目录查看：

```bash
tail -n 30 /home/admin/gwansy-github-sync/state/sync.log
```

我已配置好每月任务；首次手工同步 34 篇成功。定期自动触发要在下一个计划时点查看实际执行记录，不能仅凭点了保存就声称长期稳定运行。同步失败也不影响现有网页，处理错误后手动重试即可。

### 9.6 以后怎么写文章？

保持原来的 GitHub 习惯，在原仓库中新增 Jekyll 文章，例如：

```text
_posts/GithubPage/2026-12-21-personal-website-from-zero.md
assets/img/personal-site-guide/00-cover.png
```

Markdown 头部使用现有主题的 front matter，图片采用仓库根路径：

```markdown
---
layout: post
title: "我的新技术笔记"
date: 2026-12-21
categories: [Linux]
---

在这里写正文。

![示意图](/assets/img/personal-site-guide/00-cover.png)
```

这只是格式示例，不要重复创建本教程或使用不存在的图片路径。日期改成实际发布日期。

在 Mac 上确认 diff 不含敏感信息后：

```bash
git status
git add _posts assets
git diff --cached
git commit -m "新增技术博客"
git push
```

GitHub Pages 按你原有的构建流程更新；阿里云个人主页在下一次成功同步后更新博客副本。我的 Mac 关机，同步也可以在阿里云服务器上运行。
这里的“同步”始终是**单向的、周期性的本地副本更新**。我不会再为博客维护两份 Markdown，也不会因为同步博客而覆盖个人简介或应用中心。

## 10. 上线检查清单与参考资料

如果你从零开始，按照这份清单逐项检查：

- [ ] 确认目标访客、服务器地域和适用备案要求，核对续费及流量费用。
- [ ] 购买并正常登录轻量服务器，识别系统及资源规格。
- [ ] 1Panel 管理入口受限、密码安全，Docker 和 OpenResty 正常运行。
- [ ] 创建静态站点，将 index.html 及资源放在正确网站根目录。
- [ ] 验证站点本机 HTTP 服务，再验证合法公开访问。
- [ ] 配置域名解析、受信任且匹配的 HTTPS 证书及自动续签。
- [ ] 没有在公开目录中泄露备份、.git、私钥、密码或配置。
- [ ] 保存源码、设置备用恢复方式，定期检查日志和使用量。
- [ ] 可选：已有 GitHub Pages 时，完成只读博客副本首次同步，并验证计划任务运行记录。

这次搭建让我理解了“拥有一个个人网站”并不是买一台服务器那么简单。服务器、运行环境、网络、网页文件和内容管理是不同的层次。掌握这些基础后，新应用的上线以及后续维护都会更有方向。

搭建过程让我最有成就感的，不只是能通过浏览器访问自己的页面，而是终于有了一个能够自己决定布局、内容和功能的个人数字空间。

### 官方资料

以下链接供核对版本、界面及技术要求；本文中的实际错误及同步统计来自我本次实践，其余建议按对应文档整理。

- 阿里云：[轻量应用服务器创建指南](https://help.aliyun.com/zh/simple-application-server/user-guide/create-a-server) · [产品镜像](https://help.aliyun.com/zh/simple-application-server/product-overview/images) · [防火墙规则](https://help.aliyun.com/zh/simple-application-server/user-guide/manage-the-firewall-of-a-server) · [镜像加速器](https://help.aliyun.com/zh/acr/user-guide/accelerate-the-pulls-of-docker-official-images)
- 1Panel：[云市场部署](https://docs.fit2cloud.com/1panel/v1/installation/ali-cloud/) · [命令行工具](https://docs.fit2cloud.com/1panel/v1/installation/cli/) · [创建网站](https://docs.fit2cloud.com/1panel/v1/user-manual/websites/website-create/) · [证书申请](https://docs.fit2cloud.com/1panel/v1/user-manual/websites/certificate-create/) · [计划任务](https://docs.fit2cloud.com/1panel/v1/user-manual/cronjobs/)
- Nginx：[HTTPS 服务器与 SNI](https://nginx.org/en/docs/http/configuring_https_servers.html)
- Let's Encrypt：[IP 地址与短期证书](https://letsencrypt.org/2026/01/15/6day-and-ip-general-availability/)
- Docker：[导出镜像](https://docs.docker.com/reference/cli/docker/image/save/) · [导入镜像](https://docs.docker.com/reference/cli/docker/image/load/)
- Alibaba Cloud Linux：[多版本 Python 共存](https://help.aliyun.com/zh/alinux/support/install-a-newer-python-3-on-alibaba-cloud-linux-3)
- Pandoc：[安装说明](https://pandoc.org/installing.html)
- GitHub：[GitHub Pages 与 Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll)
