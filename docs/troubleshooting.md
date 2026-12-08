# 自检与排错

以下命令在路由器 SSH 里执行。线路参数用 UCI 段名（如 `wancm1`），省略时默认第一条线路。

```sh
zzucampusnetagent status              # 全部线路状态 JSON
zzucampusnetagent query [线路]        # 单条线路状态
zzucampusnetagent login [线路]        # 用已保存的配置登录
zzucampusnetagent logout [线路]       # 注销
zzucampusnetagent reauth [线路]       # 注销 → 隔 1 秒 → 登录；不带参数 = 全部线路
zzucampusnetagent watchdog [线路...]  # 手动跑一次掉线检测（默认全部线路）
logread -e zzucampusnetagent          # 认证、看门狗、故障摘除日志
logread -e multipath                  # 多路聚合重建日志
crontab -l                            # 定时任务（# zzucampusnetagent-reauth / -reauth-line / -watchdog）
ubus call service list '{"name":"zzucampusnetagent"}'   # 秒级检测时确认 watchdog-loop 在运行
```

## 常见问题

**页面看不到状态。** 先确认 `zzucampusnetagent query` 能返回 `"status": "online"`；后端正常的话，浏览器按 Ctrl+F5 强刷。

**状态是 `nonet`（外网不通）。** 认证服务器显示在线但该线路外网不通，常见于运营商侧会话失效；`reauth` 该线路即可，开了掉线检测时会自动处理。若是学校出口本身故障，重认证也无效，等出口恢复即可。
检测地址可自定义（须返回 HTTP 204）：`uci add_list zzucampusnetagent.config.probe_url=<地址>`；关闭检测：`uci set zzucampusnetagent.config.probe=0`，改完 `uci commit`。

**线路被摘除了。** 状态 JSON 带 `"removed": true`，日志有 `failover: [线路] <设备> removed from multipath`。标记文件在 `/var/run/zzucampusnetagent/down/`（重启清空），由 `99-multipath` 读取；没装该脚本时只记标记，不影响路由。组间兜底时日志有 `multipath: main: N path(s) (own lines all down, borrowing: ...)`。

**登录返回 `result: 0`，提示账号密码为空。** 先在页面填好并【保存并应用】。

**登录一直失败。** 核对运营商是否选对、密码是否正确、`baseurl` 是否正确。

**`crontab -l` 没有任务。** 确认已勾选每天定时重新授权（或掉线检测），并点过【保存并应用】。

**定时重认证日志是 `logout failed (HTTP请求超时！！), login failed (IP: ... 已经在线！)`。** 原 ePortal 注销接口已不可用。选一个独立的未认证校园网接口填到设置里的 **定时自助注销接口**，并保存应用；之后日志变成 `scheduled self re-auth [线路]: logout ok, login ok, now: online`。接口未配置、无法路由到自助系统、自助登录失败或需要验证码时会跳过并记日志，不会强行重登。建立接口的命令见 [how-it-works.md](how-it-works.md#建立管理接口)。

**自助注销日志是 `线路仍在线（自助系统未执行下线）`。** 学校自助系统对「强制离线」有限流：短时间内连续踢多次时，`tooffline` 仍返回 `success:true` 但不执行。每条线路只在必要时踢 2 次（间隔 15 秒），所以每天一次定时任务是够用的；频繁手动点注销/重新认证会进入这个限流状态，等几分钟再试即可。日志里出现 `已注销，但线路已被重新登录` 则是掉线自动重登抢先登录了。

**点了注销，过十几秒又自己上线了。** 开着「掉线自动重登」时，掉线检测发现线路离线会立即重新登录，这也是手动重新认证日志里出现 `already online` 的原因。要真正保持下线，先把掉线检测和定时重认证关掉；日志里的 `已注销，但线路已被重新登录` 就是这个情况。
