# 资产 ↔ 主站关系（核心）

信息收集的产出不是域名清单，是 **「这条资产凭什么跟主站有关」**。模板和测试用同一张表，本文件只讲怎么选「与主站关系类型」。

输出列（与 templates / tests 相同，禁止改名）：

| 资产 | 发现来源 | 解析(A/CNAME/证书) | 与主站关系类型 | 关系证据（一句话+如何验证） | 是否建议扩 scope | 当前授权状态 | 下一步 |

## 主站是什么

```text
主站 {main_site} = 用户指定的一级目标
  例：用户说「打这个」并给出 https://www.pinview.com.tw/
      → {main_site}=https://www.pinview.com.tw/
      → {apex}=pinview.com.tw
      → www 只是主机名，不是 apex

apex {apex} = 注册域（eTLD+1）
资产        = 侦察里冒出来的主机 / URL / IP / 证书名
```

未写清联系的资产，视为 **未完成收集**，不能进入扫描。

## 判定顺序（遇到一条资产按此往下走）

```text
1. 就是 {main_site} / 同证 SAN / 反解同一站点     → same-host
2. 已授权主机上出现同一后台/源码/phpinfo/上传口   → shared-backend
3. 主机名属于 {apex}（含 news/dev/test）          → same-apex
4. 主站页面/JS/跳转/SSO/Cookie 域指向它，且非公共CDN → linked-app
5. WHOIS/备案/页脚公司/证书 Org 相同               → same-org
6. 仅 A 记录与主站相同                             → same-ip
7. 证据不足，或明确公共第三方                      → unrelated
```

只选 **一个主类型**。更弱的观察写进「关系证据」。

`news.{apex}` 与 www 同 IP：主类型 **same-apex**（同注册域已足够），证据可写「亦 A={origin_ip}」。不要标成 same-ip 然后去「建议扩 scope」——它已在 apex 内。

## 七类关系：证据与 scope

### same-host

- **何时**：用户指定的主站；或证书 SAN 同时覆盖该名与主站；或 PTR/反解指回同一站点。
- **证据例**：`证书 SAN 含 {apex} 与 www.{apex}；python recon_cert.py www.{apex} 复验`。
- **扩 scope**：`否（已在范围内）`。
- **授权**：该名已在 scope → `granted`。
- **常见错**：把「看起来像官网的另一个域」标 same-host。没有 SAN/同主机证据就降级。

### same-apex

- **何时**：`*.{apex}`，含 `{sibling}`、`dev.{apex}`、`test.{apex}`。即使 A 记录在另一朵云。
- **证据例**：`{sibling} 的注册域是 {apex}；Resolve-DnsName {sibling}`。
- **扩 scope**：用户已授整个 apex → `否（已在范围内）`；只授了 www → `是（须用户确认）`。
- **常见错**：dev/test 解析到 `{dev_ip}` 就当成无关云主机丢掉。域名关系还在。

### same-ip

- **何时**：只有 A 相同。标题、证书 CN/Org、页脚品牌都对不上。
- **证据例**：`{same_ip_other} 与 www.{apex} 均 A={origin_ip}；首页品牌不同。被动反查 + 对照标题`。
- **扩 scope**：**必须** `否（默认不扩）`。若用户要评估旁站，另写一行建议，等确认后才改授权。
- **授权**：`pending-confirm` 或 `out-of-scope`。
- **禁止**：把同 IP 当主站打；对未知 Host 做碰撞；把 CDN 任播 IP 上的邻居当成旁站。
- **为何弱**：共享虚拟主机 / 整柜出租极常见，同 IP ≠ 同业务 ≠ 同授权。

### same-org

- **何时**：WHOIS 注册人、备案主体、页脚公司名、证书 Organization 与主站相同，但注册域不同。
- **证据例**：`页脚公司名与 WHOIS registrant 一致；whois {other} 对照主站页脚`。
- **扩 scope**：**必须** `否（默认不扩）`，单独问用户。
- **禁止**：把集团公司全部域名自动拉进 scope。

### linked-app

- **何时**：主站 HTML/JS 出现明确业务链：商城、SSO、登录跳转、Cookie Domain 写到兄弟域。
- **证据例**：`home.html 页脚 href=https://{linked_shop}/ ；Select-String 可复验`。
- **扩 scope**：业务链 → `是（须用户确认）`；广告/统计/字体 → 改标 `unrelated` 或本类型但 `否（默认不扩）`。
- **授权**：确认前 `pending-confirm`。
- **禁止**：报告里粘贴真实 Cookie 值。只写 Cookie **域**（如 `Domain=.{apex}`）。

### shared-backend

- **何时**：已授权面上看到同一后台路径、同一错误页指纹、同一上传入口或 phpinfo 路径。
- **证据例**：`两台主机均暴露相同 /Manage/Login ；路径对比（脱敏）`。
- **扩 scope**：仍在 `{apex}` 内 → `否（已在范围内）`；跨注册域 → `是（须用户确认）`。
- **禁止**：凭「都是 PHP」就标 shared-backend。

### unrelated

- **何时**：公共 CDN/统计/字体/支付收银台；反查 IP 冒出来但对不上品牌/组织/链接；证据不够。
- **证据例**：`{tracker} 是公共统计域名；主站 script src 引用，无业务归属`。
- **扩 scope**：`否（默认不扩）`。
- **授权**：`unrelated-blocked`。
- **禁止**：当授权目标打。宁可标 unrelated 少打，也不要脑补「可能是他们的」。

## 扩 scope 怎么写（给用户看的一句）

```text
建议扩 scope（待你确认，确认前不打）：
- 资产：{same_ip_other}
- 类型：same-ip
- 理由：与 {www.apex} 共享 A={origin_ip}，品牌不同
- 风险：可能是无关租户
- 你回复「确认把 {same_ip_other} 纳入」之后才改授权状态
```

未得到这句话的确认 → 表里保持 `pending-confirm`，下一步只能是「只记录」。

## 和模板列如何对上

| 你要回答的问题 | 填哪一列 |
|----------------|----------|
| 这是什么主机/URL？ | 资产 |
| 怎么发现的？ | 发现来源 |
| DNS/证书看到什么？ | 解析(A/CNAME/证书) |
| 跟主站哪一种联系？ | 与主站关系类型 |
| 为什么？怎么复验？ | 关系证据（一句话+如何验证） |
| 要不要请用户扩大授权？ | 是否建议扩 scope |
| 现在能不能打？ | 当前授权状态 |
| 接下来具体做什么？ | 下一步 |
