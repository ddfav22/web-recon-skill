# 信息收集模板（与测试同构）

列名是唯一契约。`tests/recon-cases.md` **必须用同一组列**填「期望填写」，禁止另起评分表。

## 列名（锁定，8 列）

| 资产 | 发现来源 | 解析(A/CNAME/证书) | 与主站关系类型 | 关系证据（一句话+如何验证） | 是否建议扩 scope | 当前授权状态 | 下一步 |

少一列、改名、拆成「得分/是否通过」= 失败。

## 受控取值

| 列 | 只许这些值 |
|----|------------|
| 与主站关系类型 | `same-host` `same-apex` `same-ip` `same-org` `linked-app` `shared-backend` `unrelated` |
| 是否建议扩 scope | `否（已在范围内）` `否（默认不扩）` `是（须用户确认）` |
| 当前授权状态 | `granted` `pending-confirm` `out-of-scope` `unrelated-blocked` |

占位符：`{main_site}` `{apex}` `{sibling}` `{same_ip_other}` `{origin_ip}` `{dev_ip}` `{linked_shop}` `{tracker}` `{www.apex}`。

## 填写规则

- 每一行 = 一条资产。禁止只写域名。
- 「与主站关系类型」必填，且必须解释**为什么算相关**。
- 「关系证据」= 一句话结论 + 复验方法（命令或 HTML 位置）。
- `same-ip` / `same-org` → `是否建议扩 scope` 只能是 `否（默认不扩）` 或（用户已明确要求评估时）`是（须用户确认）`；**不能**写成已授权可打。
- 主类型只选一个（强→弱）：same-host > shared-backend > same-apex > linked-app > same-org > same-ip > unrelated。

## 空模板

| 资产 | 发现来源 | 解析(A/CNAME/证书) | 与主站关系类型 | 关系证据（一句话+如何验证） | 是否建议扩 scope | 当前授权状态 | 下一步 |
|------|----------|-------------------|---------------|------------------------------|------------------|--------------|--------|
| {main_site} | 用户指定 | | same-host | 用户指定主站 | 否（已在范围内） | granted | HTTP 指纹 + 抽页脚/JS |
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |

## 脱敏填表示例

设定（不要换成真实 IP/品牌进 Skill）：

```text
{main_site}     = https://www.{apex}/
{www.apex}      = www.{apex}
{sibling}       = news.{apex}
{origin_ip}     = 主站 A（脱敏）
{dev_ip}        = 异地云 A（脱敏）
{same_ip_other} = 同 IP 另一品牌主机
{linked_shop}   = 页脚商城主机
{tracker}       = 公共统计/字体 CDN
```

模式说明：新闻站常见「www/apex 同证同 IP、news 同机子域、dev/test 异地云子域、同 IP 另品牌、页脚商城、JS 里公共 CDN」。表内一律占位。

| 资产 | 发现来源 | 解析(A/CNAME/证书) | 与主站关系类型 | 关系证据（一句话+如何验证） | 是否建议扩 scope | 当前授权状态 | 下一步 |
|------|----------|-------------------|---------------|------------------------------|------------------|--------------|--------|
| www.{apex} | 用户指定 | A={origin_ip}；SAN={apex},www.{apex} | same-host | 用户指定主站；`Resolve-DnsName` + 读证书 SAN 复验 | 否（已在范围内） | granted | 指纹 Server/框架；落 home.html 抽外链 |
| {apex} | 证书 SAN + DNS | A={origin_ip}；SAN 含本主机 | same-host | 与 www 同证同 A；对比首页 body 是否同源站 | 否（已在范围内） | granted | 打开 https://{apex}/ 做内容比对 |
| {sibling} | crt.sh / DNS | A={origin_ip}；SNI 证书可能仅 www | same-apex | 主机名落在 {apex}；`Resolve-DnsName {sibling}` | 否（已在范围内） | granted | 存活 + 标题/框架指纹（域内） |
| dev.{apex} | DNS | A={dev_ip}（异地云，≠源站） | same-apex | 子域属于 {apex}，IP 不同；DNS 复验 | 否（已在范围内） | granted | 轻量 HTTP/端口；全 filtered 则只记录 |
| test.{apex} | DNS | A={dev_ip} | same-apex | 同 dev，同注册域 | 否（已在范围内） | granted | 同 dev.{apex} |
| {same_ip_other} | 被动反查 IP | A={origin_ip}；证书 Org/CN ≠ {apex} | same-ip | 仅共享 A；标题/页脚是另一品牌。验证：DNS A 相同 + 首页品牌不同 | 否（默认不扩） | pending-confirm | **只记录**；用户书面确认前禁止对该主机 ACT |
| {linked_shop} | 主站页脚/JS | A≠{origin_ip}；无共同 SAN | linked-app | 页脚「商城」href 指向该域；打开主站 HTML 搜该主机名 | 是（须用户确认） | pending-confirm | 确认前禁止扫描；可摘一段 href 作证据 |
| {tracker} | 主站 JS 外链 | 公共 CDN | unrelated | 公共统计/字体，无业务归属；主机名公开可查 | 否（默认不扩） | unrelated-blocked | 标第三方，禁止当目标打 |

## 复制到报告时

保留 8 列。可在表下追加端口/组件段落，但**不要**另做一张「域名清单」替代本表。
