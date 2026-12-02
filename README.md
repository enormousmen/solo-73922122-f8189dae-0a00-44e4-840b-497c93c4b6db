# 单区辅 DNS 演练台（Flask + Docker Compose）

一个用于值班演练的**单区辅助 DNS** 教学/演练系统：浏览器里改模拟主区、**发布版本**、核对 SOA 序列号、发起/暂停/中断/重试区域传送、推进虚拟时钟，并向**本地真实 UDP DNS 服务**发 A 查询。

**发布模型（本次修复核心）**：主区分为「工作区」与「已发布区」。记录编辑、未改序列号的 SOA 修改只落在工作区（留待发布）；点「发布新版本（Serial +1）」或在 SOA 表单里**手动改序列号并应用**，才会把当前 SOA 与整区记录一并快照为已发布区。辅区同步与断传重试**只取受理时最新的已发布区**核对 SOA 并锁定快照传送——发布后未再发布的改动绝不会混进上一次发布的序列号里下发。传送未完成时辅区继续用**上一份完整区域**应答；虚拟时间越过 SOA `expire` 后一律返回 **SERVFAIL**；序列号相同则只续期，序列号变化则必须等新区**全部收齐后整区原子替换**再续期；传送途中可再次发布，在途任务仍传原选定版本。

- 演练区：`example.test`（单区）
- Web 控制台：`http://localhost:8000`
- DNS UDP 服务：`localhost:5353/udp`（容器内监听 `0.0.0.0:5353`）

---

## 1. 快速开始（Docker Compose，推荐）

```bash
docker compose up --build -d
```

启动后：

1. 浏览器打开 <http://localhost:8000>，即可看到演练控制台。
2. 宿主机直接发 UDP A 查询（任选其一）：

```bash
# 方式 A：仓库自带的零依赖小客户端（Python 标准库）
python3 scripts/dig_lite.py 127.0.0.1 5353 www.example.test A

# 方式 B：系统 dig（需安装 dnsutils / bind-utils）
dig -p 5353 @127.0.0.1 www.example.test A
dig -p 5353 @127.0.0.1 example.test SOA
```

3. 看日志 / 停止：

```bash
docker compose logs -f dns-drill
docker compose down          # 停止并删除容器（状态在内存，down 即重置）
```

端口映射：`8000/tcp`（控制台与 HTTP API）、`5353/udp`（DNS）。
构建镜像基于 `python:3.12-slim`，仅依赖 `Flask==3.1.3`；容器带 `HEALTHCHECK` 探测 `/healthz`。

可调环境变量（见 `docker-compose.yml`）：

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `WEB_PORT` | `8000` | Flask 监听端口 |
| `DNS_HOST` | `0.0.0.0` | UDP DNS 绑定地址 |
| `DNS_PORT` | `5353` | UDP DNS 端口 |
| `DNS_QUERY_TARGET` | `127.0.0.1` | 网页后端发起 UDP 查询的目标（容器内回环） |
| `TRANSFER_CHUNK_INTERVAL` | `0.7` | 模拟 AXFR 每个数据块的真实间隔秒数（调小加快演练） |

> 网页上的「发送查询」不是直接调函数：Flask 后端会用原始 UDP socket 向 `DNS_QUERY_TARGET:DNS_PORT` 发标准 DNS 报文并解析响应，因此页面查询与 `dig` 走的是同一条 UDP 服务路径。

## 2. 无 Docker 时本地运行

```bash
python3 -m pip install -r requirements.txt   # Debian 12 需加 --break-system-packages 或使用 venv
python3 run.py
# 控制台 http://127.0.0.1:8000 ，DNS UDP 127.0.0.1:5353
```

验证脚本（先启动服务，再另开终端）：

```bash
python3 scripts/smoke_test.py                      # 71 项端到端断言
WEB_BASE=http://127.0.0.1:8010 DNS_PORT=5354 \
  python3 scripts/smoke_test.py                    # 指向自定义端口
```

## 3. 推荐演练剧本（与页面第 ④ 区一致）

初始状态：主区与辅区 SOA serial 均为 `2026120101`，辅区已持有完整区域；虚拟时钟锚定 `2026-12-01 09:00:00 UTC`；默认 `refresh=600s / retry=120s / expire=1800s / minimum=60s`。

1. **基线应答**：页面查 `www.example.test A` → `NOERROR 10.0.0.11`（带 AA 位）。
2. **制造过期**：点「+30 分钟」（或自定义 `1860` 秒）使虚拟时间越过 expire 截止（09:30 UTC）→ 再查 → `SERVFAIL`，顶部徽章变红。
3. **同序列号续期恢复**：点「核对 SOA 并同步」→ 已发布区与辅区 serial 相同 → 只刷新 `refresh/expire` 截止 → 查询恢复 `NOERROR`。
4. **改主区 + 发布**：在主区表编辑 `www` 的 A 记录为 `10.0.0.99`，点「发布新版本（Serial +1）」→ 当前 SOA 与整区记录一并快照为已发布区 `2026120102`。
5. **发布后改动留待发布**：再把 `www` 改为 `10.0.0.100`、SOA `expire` 改为 `2400`（都**不发布**）→ 状态卡与①区出现「有改动待发布（记录 + SOA）」，已发布区仍是 `…102 / 10.0.0.99 / expire 1800`。
6. **同步只取已发布区**：点「核对 SOA 并同步」→ 传送目标 `…102`；收齐提交后辅区为 `…102 / 10.0.0.99 / expire 1800`——未发布的 `.100` 与 `2400` **没有**混进旧序列号。再点「发布新版本」（`…103`）并同步，辅区才更新为 `10.0.0.100 / expire 2400`。
7. **传送中观察旧区**：传送期间查询仍返回旧 IP；「暂停」进度冻结、「继续」恢复；传送途中可再次发布，在途任务仍传原选定版本，完成后下次同步再取新版本。
8. **中断 / 重试**：「中断传送」→ 暂存丢弃不提交；「重试断传」→ 按**受理时最新已发布区**重新核对并传送（中断后又发布过新版本的话，重试直接取新版本）。
9. **断传叠加过期的恢复**：发布新 serial、同步后立即中断；推进时钟越过当前 expire → 查询 `SERVFAIL`；点「重试断传」→ 新区提交并续期 → 恢复 `NOERROR`。
10. 「重置演练」随时把主区、辅区、虚拟时钟、传送任务、日志全部还原到初始状态。

## 4. 行为语义（与题目要求逐条对应）

| 要求 | 实现位置与行为 |
| --- | --- |
| Flask 演练页 | `app/web.py` + `templates/index.html` + `static/app.js`（原生 JS 轮询 `/api/state`，无外部 CDN） |
| 网页改模拟主区 | `POST /api/primary/soa`、`POST /api/primary/record`、`POST /api/primary/record/delete`：全部只写**工作区** |
| 发布新版本 | `POST /api/primary/publish`：serial +1（uint32 回绕）并把当前 SOA + 整区记录快照为**已发布区**；`POST /api/primary/soa` 中**手动改序列号**并应用同样发布整区；序列号未变的 SOA 修改与记录编辑留待发布（`engine._publish_locked` / `_pending_locked`） |
| 网页显示已发布序列号与待发布标记 | `/api/state` 返回 `published{serial, soa, records, pending_changes, pending_soa, pending_records}`；页面状态卡「主区已发布 Serial」+ ①区发布状态条（琥珀色「有改动待发布（记录/SOA）」/ 绿色「工作区与已发布一致」） |
| 发起同步 | `POST /api/sync`：`engine.sync()` 以**受理时最新已发布区**的 serial 核对（不是工作区），写 `last_check` 与事件日志 |
| 推进时钟 | `POST /api/clock/advance {seconds}`；虚拟时钟只由按钮改变，显示 UTC；预设 +5 分/+10 分/+30 分/+1 时/+6 时/+1 天 |
| 暂停 / 中断传送 | `POST /api/transfer/pause|resume|interrupt`；工作线程用 `threading.Event` 实现可中断的分块节奏与暂停门（暂停立即冻结，连在途计时块也不投递） |
| 重试断传 | `POST /api/transfer/retry`（对 `interrupted/failed` 任务重新走 SOA 核对+传送，同样取受理时最新已发布区） |
| 向本地 UDP 服务发 A 查询 | `app/dnsserver.py` 真实 UDP socket 线程；页面 `POST /api/dns/query` 经 UDP 回环取响应；`scripts/dig_lite.py` / `dig` 可从宿主直连 5353 |
| 传送未完用上一份完整区域应答 | 传送全程只写任务暂存，`secondary.committed` 不变；`engine.dns_lookup` 始终读已提交区域 |
| 过期返回 SERVFAIL | `now >= expires_at`（含边界）时 `dns_lookup` 返回 rcode=2，`dnswire` 构造无答案的 SERVFAIL 响应 |
| 序列号相同即可续期 | 已发布 serial == committed serial → 以辅区已提交 SOA 的 refresh/expire 重置两个截止时间，日志记录 `same-renewed` |
| 序列号变了要收齐才整区替换并续期 | 已发布 serial > committed serial → **深拷贝已发布区快照**启动分块传送；只有 n/n 块完成后 `_commit_locked` 在锁内替换整个 committed 区域并重置定时器 |
| 传送途中再次发布 | 在途任务持有受理时锁定的快照，不受新发布影响；任务完成后下次同步再取最新已发布区 |
| 断传可重试 | 中断后状态 `interrupted`、暂存废弃；重试生成新任务重新传送；`generation` 机制保证重置后旧线程不会提交 |

健康度四态：`serving`（未到 refresh）→ `refresh_due`（到 refresh 未核对，**仍正常应答**，页面琥珀色提醒）→ `expired`（过 expire，SERVFAIL）；`empty`（从未有完整区域）同样 SERVFAIL。

DNS 编解码（`app/dnswire.py`，纯标准库）支持 A/NS/SOA 的查询与响应、压缩指针解析、AA 位、RCODE（NOERROR/SERVFAIL/NXDOMAIN/REFUSED）。未知但属于本区的名字返回 NXDOMAIN；过期判定优先于存在性判定。

## 5. HTTP API 一览

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/` | 演练控制台页面 |
| GET | `/healthz` | 容器健康检查 |
| GET | `/api/state` | 全量状态快照（时钟、主区工作区、**已发布区+待发布标记**、辅区、截止倒计时、传送任务、最近 500 条日志、端口配置） |
| POST | `/api/clock/advance` | `{"seconds": 1860}` |
| POST | `/api/clock/reset` | 重置整个演练 |
| POST | `/api/primary/soa` | 更新 SOA（serial/refresh/retry/expire/minimum/mname/rname）；**serial 变化即发布整区**，否则留待发布 |
| POST | `/api/primary/record` | 新增或按 `id` 编辑记录（仅工作区，留待发布） |
| POST | `/api/primary/record/delete` | `{"id": 4}`（仅工作区，留待发布） |
| POST | `/api/primary/publish` | serial +1，当前 SOA 与整区记录一并快照为已发布区 |
| POST | `/api/sync` | 以受理时最新已发布区核对 SOA → 续期或锁定快照启动传送 |
| POST | `/api/transfer/pause` / `resume` / `interrupt` / `retry` | 传送控制 |
| GET/POST | `/api/dns/query` | `?name=www.example.test&type=A` 或 JSON `{"name":...,"type":"A"}`；后端真实 UDP 回环查询，返回 rcode 与解析后的应答 |

所有变更接口成功后返回最新 `/api/state` 同构快照；参数错误返回 `400 {"error": ...}`；UDP 超时返回 `504`。

## 6. 实测结果（本沙箱，2026-12-02）

本环境**没有安装 Docker / 容器守护进程**（无 `docker`、`podman`、无 root/sudo），因此未能在此沙箱内实际执行 `docker compose up`；已用**与容器完全相同的入口 `python run.py`**（宿主 Python 3.11.2 + `requirements.txt` 锁定的 Flask 3.1.3；镜像为 python:3.12-slim，代码含 `from __future__ import annotations`，无版本兼容问题）跑通全部验证，并对 `docker-compose.yml` 做了 YAML 结构校验（端口/环境变量解析正常）。有 Docker 的机器上 `docker compose up --build -d` 即为交付启动方式。

自动化端到端套件 `scripts/smoke_test.py`（71 项断言）对最终代码启动的实例（`WEB_BASE=http://127.0.0.1:8010 DNS_PORT=5354`）**连续两轮全部通过**：

```
== 71/71 checks passed ==
ALL SMOKE CHECKS PASSED
```

覆盖：健康检查/页面/静态资源；基线 UDP A 与 SOA 应答（AA=1）；过期 SERVFAIL 与同 serial 续期恢复；发布后 7 块传送、传送中答旧区、暂停冻结（含在途计时块也不投递）、中断丢弃暂存、重试整区提交；**发布版本隔离**（Act D：发布后改记录/SOA 只标记待发布，同步只下发已发布区 `…102/10.0.0.99/expire 1800`，未发布的 `.100/2400` 不混入旧序列号；再发布后同步才下发）；**手动改序列号即发布整区**（Act E）；**传送途中再发布、在途任务仍传原版本**（Act F）；**断传重试取受理时最新已发布区**（Act G）。服务日志无 traceback / 5xx。

页面演示实录（摘要，8010/5354 实例，走页面同款 HTTP API + 真实 UDP）：

```
发布后再改 www→10.0.0.100、SOA expire→2400（不发布）
  状态：工作区 serial 2026120102 ｜ 已发布 2026120102 ｜ 待发布 True(记录+SOA)
        已发布区 expire 1800 ｜ 已发布区 www 10.0.0.99
同步 → 传送目标 serial 2026120102（7 块）
  传送途中 dig www → NOERROR 10.0.0.11（旧区照常应答）
  收齐提交 → 辅区 serial 2026120102 ｜ expire 1800 ｜ www 10.0.0.99
  dig www → NOERROR 10.0.0.99（未发布的 .100 没有混入）
再发布 → 已发布 2026120103（expire 2400, www .100）→ 同步
  辅区 serial 2026120103 ｜ expire 2400 ｜ www 10.0.0.100
手动改序列号 2026120200 并应用 SOA → 已发布 2026120200 → 同步传送 2026120200
断传重试：发布 …201 → 同步 → 中断（1/7）→ 再发布 …202 → 重试
  重试新任务目标 serial 2026120202 → 提交后 dig www → 10.0.0.102
过期：+2500s → dig → SERVFAIL；同序列号同步 same-renewed → NOERROR 恢复
```

## 7. 做成了什么 / 余项

**已做成**：

- 完整可运行的单区辅 DNS 演练系统：Flask 控制台（状态卡、主区编辑、SOA/发布、传送控制、虚拟时钟、UDP 查询台、实时事件日志、分步演练指引、toast 与进度条）+ 进程内真实 UDP DNS 服务（手写报文编解码，A/NS/SOA）。
- **发布版本模型（本次修复）**：主区分工作区/已发布区；「发布新版本」与「手动改序列号并应用 SOA」都会把当前 SOA 与整区记录一并快照发布；序列号未变的 SOA 修改与记录编辑留待发布；同步与断传重试只取受理时最新已发布区核对并锁定快照传送；传送途中可再发布而在途任务传原版本；页面显示已发布序列号并标出待发布改动。修复了「发布后再改记录/SOA，后改内容按上次发布的序列号被辅区接收」的取版错误。
- 严格实现题目要求的状态语义：完整区优先、过期 SERVFAIL、同 serial 续期、异 serial 分块传送、收齐才原子整区替换并续期、暂停（立即冻结，含在途计时块）/继续/中断/重试、重置与代际隔离。
- Dockerfile + docker-compose.yml（端口、UDP 映射、健康检查、可调节奏）+ 零依赖宿主 DNS 客户端 + 71 项端到端冒烟脚本 + 本文档。
- 已在沙箱内实测全部关键路径（两轮 71/71 与页面演示实录）。

**余项 / 已知限制**：

1. 本沙箱无 Docker 运行时，Compose 启动路径未在本机实跑（已用与容器相同的入口与环境变量验证，compose 文件通过 YAML 结构校验）；在有 Docker 的机器上执行 `docker compose up --build -d` 即为交付启动方式（镜像构建需访问 PyPI 拉取 Flask）。
2. 区域传送是**进程内分块模拟**（按真实墙钟节奏投递块、可暂停/中断），没有实现真实 AXFR/TCP 53 报文；UDP 5353 上的 A/NS/SOA 应答是真实报文链路。若后续要接真实 BIND/Primary，可把 `engine` 的传送驱动替换为 dnspython AXFR 客户端。
3. 状态仅存内存，容器重启/`down` 后回到初始剧本；未做持久化与多用户/权限隔离（演练台定位为单机值班演练）。
4. 序列号比较按简单整数大小（演练内 serial 单调 +1），未实现 RFC 1982 序列号环绕比较；手动把 serial 改小会按「主区更旧、不回滚」记录日志。
5. DNS 服务只实现演练所需的 A/NS/SOA 与最小 RCODE；未做 EDNS、TCP、DNSSEC、TSIG 与真实 TTL 递减（响应 TTL 取记录配置值）。
6. Flask 内置服务器用于演练足够；若要长期部署，建议换成 gunicorn/waitress（UDP 线程随进程启动的结构不变）。
