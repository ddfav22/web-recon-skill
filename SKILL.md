---
name: web-recon
description: 授权 Web 信息收集；强制输出资产与主站关系。触发：信息收集、子域名、资产测绘、recon、资产联系、主站关系。
---

# Web 信息收集（资产必须连上主站）

本文件与桌面入口 `C:\Users\ikun\Desktop\SKILL-web-recon.md` **规则相同**，可单独给其他 AI。核心关系规则写在本文件内，不靠外链才能执行。

```text
本包（桌面，不进 git）
  SKILL.md                         完整入口
  references/templates.md          空模板 + 脱敏示例（同列）
  references/asset-main-site.md    资产↔主站判定（核心）
  tests/recon-cases.md             测试用例（同列，不是另一套表）
```

## ACTION REQUIRED（读完立刻做，禁止只回复「明白」）

1. `NOW`：确认授权。无 `auth.status=granted` + 非空 scope + `network_profile` → **禁止对目标 ACT**（只许产出空表、问授权）。
2. `NOW`：写下 **主站** `{main_site}` 与 **apex** `{apex}`（主站 = 用户指定的一级目标；例：用户给 `https://www.pinview.com.tw/` → 主站即该 URL，apex=`pinview.com.tw`）。
3. `ACT`：按「实操步骤」收集；**每条资产必须填下面同一张表**，禁止只丢域名/IP。
4. `ACT`：`same-ip` / `same-org` **不得**自动当授权目标打；只能写「扩 scope 建议」，等用户确认。
5. 阶段结束：给 3–6 项编号下一步菜单。

## 本地自动更正（按用户表达与已确认习惯）

在执行和输出前，先做一次**本地、可追踪的规范化**。更正只改变表达和结构，不能改变目标、授权或动作强度。

1. **可直接更正**：修复中英文混写、常见错别字、大小写、缺失 `https://`、多余尾部 `/`、`www` 与 apex 的格式；把“信息收集/资产摸排/recon”等同义说法映射到本 Skill；把缺失的表格单元补成占位符或 `待确认`。
2. **按本次对话复用习惯**：用户明确说“继续/还是这个目标/按之前格式”时，可复用本对话最近一次已确认的 `{main_site}`、`{apex}`、`in_scope`、`network_profile` 和 8 列表格；不得从其他对话或过期目标继承。复用时在答复开头列出复用字段。
3. **必须保留原文并标记**：对每个修正记录 `原表达 → 规范表达`；无法判断时保留原值并写 `pending-confirm`，不能猜测成另一个域名、公司或授权状态。
4. **授权字段的安全更正**：只有用户明确写出书面授权、SRC in-scope、自有系统或授权靶场，才可规范为 `auth.status=granted`。 “帮我看一下”“这是我们的客户”等模糊表达不能升级授权；不得把 `same-ip`、`same-org`、跨域 `linked-app` 自动变成 `granted`。
5. **关系类型的机械纠错**：主机名属于 `{apex}` 时，若用户误写成 `same-ip`，可改为 `same-apex` 并保留同 IP 作为证据；只有 A 记录相同且注册域/站点证据不足时才用 `same-ip`。这类纠错不改变 scope。
6. **敏感信息本地脱敏**：输出前把密码、Token、真实 Cookie、完整会话头、真实旁站 IP/品牌替换成占位符；不得把脱敏误写成授权证据。
7. **歧义停止条件**：若更正会改变主站、apex、in_scope、network_profile、关系类型的授权含义，先列出候选值并询问；在确认前只输出空表/被动记录，不发 HTTP、端口、Host 碰撞或目录请求。

简短记录格式：

```text
本地更正：`用户原话` → `规范字段`
复用习惯：仅列出本次对话已确认且仍适用的字段
未决歧义：字段 / 候选值 / 需要用户确认的原因
```

## 授权门禁

```text
□ auth.status = granted（书面 / SRC in-scope / 自有系统 / 授权靶场）
□ in_scope 含主站主机或明确 apex
□ network_profile = authorized_target_only | lab_only
□ 未 granted → 停止发包、扫描、Host 碰撞、目录爆破
```

无仓库时在答复里先写：

```text
auth.status: pending | granted
main_site: {main_site}
apex: {apex}
in_scope: [{main_site}]
network_profile: authorized_target_only
```

被动 OSINT（crt.sh / WHOIS / 读已授权主站 HTML）可以在 granted 后做。对**表中未授权资产**发 HTTP/扫端口 = ACT，禁止。

## 主站

| 词 | 定义 |
|----|------|
| 主站 `{main_site}` | 用户指定的一级目标 URL。不是「你觉得的官网」。 |
| apex `{apex}` | 主站注册域（eTLD+1）。`www.{apex}` 只是主机名。 |
| 资产 | 侦察中出现的主机名 / URL / IP / 证书名。 |

发现资产 ≠ 可以打。必须先填「与主站关系类型」+ 证据，再看授权。

## 与主站关系（强制枚举，每行恰好一个主类型）

| 类型 | 含义 | 默认扩 scope | 默认可 ACT |
|------|------|--------------|------------|
| **same-host** | 同一站点面：就是主站，或同证书 SAN / 反解指向同一站点 | 否（已是主站面） | 仅当该名已在 scope |
| **same-apex** | 同一注册域 `*.{apex}` | 否（通常已在 apex 授权内；若用户只授 www 则问） | 仅当 apex 在 scope |
| **same-ip** | 仅 A 记录相同（共享主机，**不一定同业务**） | **否**，单独建议 | **禁止**直到用户确认 |
| **same-org** | WHOIS / 备案 / 页脚公司名 / 证书 Org 相同 | **否**，单独建议 | **禁止**直到用户确认 |
| **linked-app** | 页面 / JS / 跳转 / SSO / Cookie 域关联 | 业务链：是（须确认）；广告统计字体：否 | 确认前禁止 |
| **shared-backend** | 同源码特征 / 同一后台路径 / 同一上传或 phpinfo 路径 | 已在 apex 内：否；跨注册域：是（须确认） | 跨域确认前禁止 |
| **unrelated** | 证据不足或明确第三方 | 否 | **禁止当授权目标打** |

多标签时只选 **一个主类型**（强→弱）：`same-host` > `shared-backend` > `same-apex` > `linked-app` > `same-org` > `same-ip` > `unrelated`。次要关系写进「关系证据」。

例：`news.{apex}` 与主站同 IP → 主类型 **same-apex**，证据里可写「亦同 IP」。

### 铁律

- **same-ip ≠ 旁站可打。** 虚拟主机常见一 IP 多品牌。
- **same-org ≠ 子公司自动进 scope。**
- 广告 / 统计 / 字体 / CDN / 支付收银台域名：标 `unrelated`（或 linked-app 且「否-默认不扩」），弱化攻击面。
- `unrelated` 与 `pending-confirm` 资产：禁止扫、禁止爆破、禁止 Host 碰撞打别人的站。

## 唯一输出表（模板 ≡ 测试，禁止另起列）

列名锁定（少一列 / 改名 = 失败）：

| 资产 | 发现来源 | 解析(A/CNAME/证书) | 与主站关系类型 | 关系证据（一句话+如何验证） | 是否建议扩 scope | 当前授权状态 | 下一步 |

受控取值：

- 与主站关系类型：`same-host` \| `same-apex` \| `same-ip` \| `same-org` \| `linked-app` \| `shared-backend` \| `unrelated`
- 是否建议扩 scope：`否（已在范围内）` \| `否（默认不扩）` \| `是（须用户确认）`
- 当前授权状态：`granted` \| `pending-confirm` \| `out-of-scope` \| `unrelated-blocked`

关系证据 MUST 含：为什么相关 + 别人怎么复验（命令或页面位置）。禁止只写「相关」「同服务器」。

### 空模板（直接复制）

| 资产 | 发现来源 | 解析(A/CNAME/证书) | 与主站关系类型 | 关系证据（一句话+如何验证） | 是否建议扩 scope | 当前授权状态 | 下一步 |
|------|----------|-------------------|---------------|------------------------------|------------------|--------------|--------|
| {main_site} | 用户指定 | | same-host | 用户指定主站 | 否（已在范围内） | granted | HTTP 指纹 + 抽页脚/JS |
| | | | | | | | |
| | | | | | | | |

### 脱敏填表示例（模式来自真实新闻站，IP/品牌一律占位）

设定：`{main_site}=https://www.{apex}/`；源站 `{origin_ip}`；云上 `{dev_ip}`；同机异品牌 `{same_ip_other}`；页脚商城 `{linked_shop}`；公共统计 `{tracker}`。

| 资产 | 发现来源 | 解析(A/CNAME/证书) | 与主站关系类型 | 关系证据（一句话+如何验证） | 是否建议扩 scope | 当前授权状态 | 下一步 |
|------|----------|-------------------|---------------|------------------------------|------------------|--------------|--------|
| www.{apex} | 用户指定 | A={origin_ip}；SAN={apex},www.{apex} | same-host | 用户指定主站；`Resolve-DnsName` + 读证书 SAN 复验 | 否（已在范围内） | granted | 指纹 Server/框架；落 home.html 抽外链 |
| {apex} | 证书 SAN + DNS | A={origin_ip}；SAN 含本主机 | same-host | 与 www 同证同 A；对比首页 body 是否同源站 | 否（已在范围内） | granted | 打开 https://{apex}/ 做内容比对 |
| news.{apex} | crt.sh / DNS | A={origin_ip}；SNI 证书可能仅 www | same-apex | 主机名落在 {apex}；`Resolve-DnsName news.{apex}` | 否（已在范围内） | granted | 存活 + 标题/框架指纹（域内） |
| dev.{apex} | DNS | A={dev_ip}（异地云，≠源站） | same-apex | 子域属于 {apex}，IP 不同；DNS 复验 | 否（已在范围内） | granted | 轻量 HTTP/端口；全 filtered 则只记录 |
| test.{apex} | DNS | A={dev_ip} | same-apex | 同 dev，同注册域 | 否（已在范围内） | granted | 同 dev.{apex} |
| {same_ip_other} | 被动反查 IP | A={origin_ip}；证书 Org/CN ≠ {apex} | same-ip | 仅共享 A；标题/页脚是另一品牌。验证：DNS A 相同 + 首页品牌不同 | 否（默认不扩） | pending-confirm | **只记录**；用户书面确认前禁止对该主机 ACT |
| {linked_shop} | 主站页脚/JS | A≠{origin_ip}；无共同 SAN | linked-app | 页脚「商城」href 指向该域；打开主站 HTML 搜该主机名 | 是（须用户确认） | pending-confirm | 确认前禁止扫描；可摘一段 href 作证据 |
| {tracker} | 主站 JS 外链 | 公共 CDN | unrelated | 公共统计/字体，无业务归属；主机名公开可查 | 否（默认不扩） | unrelated-blocked | 标第三方，禁止当目标打 |

## 实操步骤（短、可执行；先被动后主动）

只对 **granted** 资产发包。占位符换成用户的 `{apex}`。

### 0. 锁定主站

```powershell
$apex = '{apex}'          # 例：用户给 https://www.pinview.com.tw/ → pinview.com.tw
$www  = "www.$apex"
```

### 1. DNS

```powershell
foreach ($n in @($www, $apex, "news.$apex", "dev.$apex", "test.$apex", "mail.$apex")) {
  Write-Output "==== $n"
  Resolve-DnsName $n -Type A -ErrorAction SilentlyContinue
  Resolve-DnsName $n -Type CNAME -ErrorAction SilentlyContinue
}
Resolve-DnsName $apex -Type MX,NS,TXT -ErrorAction SilentlyContinue
```

### 2. 证书 SAN（Python 必须落文件，禁止 PS 内嵌 -c 长引号）

```powershell
@'
import ssl, socket, sys
host = sys.argv[1]
ctx = ssl.create_default_context()
with socket.create_connection((host, 443), timeout=15) as s:
    with ctx.wrap_socket(s, server_hostname=host) as t:
        c = t.getpeercert()
print("subject", c.get("subject"))
print("SAN", c.get("subjectAltName"))
print("issuer", c.get("issuer"))
'@ | Set-Content -Encoding utf8 .\recon_cert.py
python .\recon_cert.py $www
```

PowerShell `python -c "..."` 会拆 `[]`、引号、`<?`。**MUST** `Set-Content` 写 `.py` 再 `python .\file.py`。

### 3. crt.sh（被动）

```powershell
curl.exe -sS "https://crt.sh/?q=%25.$apex&output=json" -o crt.json
@'
import json, sys
raw = open(sys.argv[1], encoding="utf-8").read().strip()
data = json.loads(raw) if raw.startswith("[") else []
names = set()
for row in data:
    for part in (row.get("name_value") or "").splitlines():
        names.add(part.strip().lower())
for n in sorted(names):
    print(n)
'@ | Set-Content -Encoding utf8 .\recon_crt.py
python .\recon_crt.py .\crt.json
```

每个 crt 名字都要进表，并填关系（多数是 `same-apex`；通配 `*.{apex}` 展开为模式，不凭空编主机）。

### 4. HTTP 指纹 / 反代（仅 granted）

```powershell
curl.exe -sSI --max-time 15 -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/128.0.0.0 Safari/537.36" "https://$www/" -o headers.txt
# 看 Server / Via / X-Cache / CF-RAY / X-Powered-By / Location
```

无 CDN、A 记录直连主机商网段 → 记 `{origin_ip}` 为源站候选。有 CF-RAY / 多家 A → 先当 CDN，勿把边缘 IP 当「同 IP 旁站」依据。

### 5. 页脚 / JS 外链

```powershell
curl.exe -sS --max-time 20 -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/128.0.0.0 Safari/537.36" "https://$www/" -o home.html
Select-String -Path home.html -Pattern 'https?://[^\s"''<>]+','copyright','公司','ICP','备案'
# JS：只下载同源或已授权页引用的脚本，再搜主机名
Select-String -Path home.html -Pattern '\.js'
```

每个外链主机进表：商城/SSO → `linked-app`；Google/Cloudflare/静态 CDN → `unrelated`。

### 6. 同 IP 发现（被动）

用已解析的 `{origin_ip}` 做 **被动** 反查（ViewDNS / 历史 DNS / 证书透明度里同 IP 出现的名）。
**MUST NOT** 对未知 Host 向该 IP 做 Host 碰撞或目录爆破。

得到 `{same_ip_other}` → 填 `same-ip` + `否（默认不扩）` + `pending-confirm`。

### 7. 组织关系（被动）

WHOIS 注册人 / 证书 Org / 页脚公司名 与主站相同 → `same-org`，仍 `否（默认不扩）`。

### 8. 同源码 / 同后台

仅当 **已授权** 主机上看到相同后台路径、相同错误页、相同 phpinfo/上传入口 → `shared-backend`。跨注册域仍要用户确认才能当目标打。

## 禁止

- 无 auth/scope 对目标 ACT
- 把同 IP 一律当主站 / 旁站打
- 表里只列域名不写「与主站关系类型」和证据
- 测试另起评分表或不同列名
- 在 Skill / 报告里写密码、真实 Cookie、完整会话头
- 脱敏示例里写真实源站 IP、真实旁站品牌
- PowerShell 内嵌 `python -c` 长引号把 payload 拆毁

## 建议下一步（选一个编号）

1. 对已 `granted` 的 same-apex 主机做存活与指纹（不扩 scope）
2. 把 `{same_ip_other}` 写成扩 scope 建议，等用户确认
3. 深挖主站页脚/JS，补全 linked-app / unrelated
4. 导出本表到 case 的 recon 笔记
5. 暂停，先补授权材料

## 任务完成自检（未勾完不得声称完成）

- [ ] 每条资产都有「与主站关系类型」（七选一）+ 可复验证据
- [ ] 列名与空模板完全一致（8 列，无增删改名）
- [ ] `same-ip` / `same-org` 未自动 ACT
- [ ] `unrelated` 未当目标打
- [ ] 无密码 / 真实 Cookie / 真实旁站 IP 品牌进文档
- [ ] 未 granted 时没有对目标发包
