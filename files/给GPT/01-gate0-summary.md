# Gate 0 · 旧现场收尾与环境归一化 · 执行摘要 · 2026-12-31

- 授权：用户 2026-12-31 22:07 回复「确认授权 Gate 0：旧现场收尾与环境归一化」→ `G3-r2-Gate0-旧现场收尾与环境归一化授权文本-已授权-20261231.md`
- 依据：G3 任务书 v1.1.8 FINAL（102,788 B / `7f430d37…f3227f`；§3.8 Gate 0 七步；机械 223/223 PASS）
- 结果：**Gate 0 七步全部完成（PASS）**；未启动 Docker、未部署代理、未跑 V0–V8、未进 S00–S13；待 GPT 核验。
- 新 run 预算监控当前状态：pid=18552 ts=2026-12-31T22:09:15.477651+08:00 sample_index=19 total=3329423176

## 步骤与证据（目录 ic27-tmp/g3-r2-20261231/00-precheck/gate0-env-normalize/）

| 步 | 内容 | 结果 | 证据 |
|---|---|---|---|
| ① | 新建并核验新 EV 预算目录 `ic27-tmp/g3-r2-20261231/08-budget/` | 空目录（0 文件；无旧样本） | `01-budget-dir.txt` |
| ② | 启动新 run Windows 预算监控（§2.9，新 EV 路径） | pid 18552；StartTime 22:07:37；首样本 ts 22:07:37.891（校验时 age 3.1s ≤10s）；`budget_state.json` 新鲜 | `02-budget-monitor-start.txt` |
| ③ | 先识别 keepalive（停 Engine 之前） | pid 395 ppid 315 `sleep 14400` start 18:26:02；来源 ZCode `resume_prep.sh`（WSL keepalive）；**auto_restart_docker=no**（纯 sleep，非服务/定时/看门狗）；只记录未终止 | `03-keepalive-identify.txt` |
| ④ | 旧 run 预算监控收尾（PID 3404 身份核验 → 停止 → 封存旧 EV） | 身份全 PASS：ID=3404、Name=python、ExecutablePath=`D:\python\python3.12.10\python.exe`、cmdline=`g1e_budget_monitor.py` 且 --log/--state 指向旧 EV、StartFileTimeUtc=134431863096241814 == 旧记录；Stop-Process → GONE；旧 EV `08-budget/` sha256 封存只读（未改） | `04-pid3404-identity.txt`、`04b-pid3404-stop.txt`、`04c-old-ev-seal.txt` |
| ⑤ | 旧 run Docker Engine 有序停止 + 恢复 masked + drop-in 安全删除 | stop_rc=0 → is-active inactive×3；mask_rc=0 → is-enabled masked×3；drop-in 核对：regular/150 B/sha `95660f16…9da7`/内容 4 行/来源 S00 记录 全 yes → 删除 + 目录删除 + daemon-reload rc=0；baseline_compare=MATCH_G1_BASELINE_dir_absent；ps 无 dockerd/containerd；docker info rc=1 | `05-engine-stop-mask-dropin.txt` |
| ⑥ | 新 run 环境归一化 + 基础网络隔离检查（§2.2 ①） | 18080/18081/18082 无监听（WSL+Windows）；无 allowlist_proxy 进程；`/root/g3-r2/` 不存在；新 EV 存在；apply isolation rc=0 GW=172.18.16.1；复验 PASS（rule 100 fwmark 0x1→lookup 100；main 无默认路由；table 100 default via 172.18.16.1；IPv6 仅 fe80::/64；rp_filter 0/0）；脚本 SHA 未变；`/root/g3/g3_allowlist_proxy.py` 不存在（Gate A 才部署） | `06-env-normalize.txt` |
| ⑦ | 证据封存 + 交 GPT 核验 | 本文件 + `MANIFEST.sha256` | `gate0-summary.md` |

## 备注 / 如实记录
- `ip route show`（main）含旧 run Engine 遗留 `docker0` 接口的 linkdown 路由 `172.17.0.0/16`（无 default；不在 §2.2 ① 复验项内）——如实登记。
- keepalive `sleep 395` 仍在（未杀，依规则）；新 run 预算监控 pid 18552 持续运行。
- 未改冻结件 / 旧 run 证据；未 commit。
- 下一步：**交 GPT 核验 Gate 0** → 核验通过后，由用户单独授权 **Gate A（代理预检：部署代理 v1.1.3 + V0–V8）**。
