# Gate 0 证据核对说明（回应 GPT建议117 · 第④步疑问）· 2026-12-31

## 结论
**`04-pid3404-identity.txt` 中 PID 3404 的 CmdLine 指向旧 EV `ic27-tmp\g3-20261231\08-budget\`，不是新 EV。** 该文件全文 **0 次**出现 `g3-r2-20261231`。
未修改任何证据文件、未重跑 Gate 0。

## 逐字原文（04-pid3404-identity.txt 第 15 行）
```
CmdLine=D:\python\python3.12.10\python.exe "D:\desk-top\NVIDIA DGX Spark黑客松\ic27-tmp\g1-20261230\scripts\g1e_budget_monitor.py" --root E:\bench-pilot-20261227 --interval 5 --log "D:\desk-top\NVIDIA DGX Spark黑客松\ic27-tmp\g3-20261231\08-budget\budget_samples.jsonl" --state "D:\desk-top\NVIDIA DGX Spark黑客松\ic27-tmp\g3-20261231\08-budget\budget_state.json"
```
- `--log` → `ic27-tmp\g3-20261231\08-budget\budget_samples.jsonl`（旧 EV）
- `--state` → `ic27-tmp\g3-20261231\08-budget\budget_state.json`（旧 EV）

## 字符串计数 / 哈希（可独立复算）
- `04-pid3404-identity.txt`：1,123 B；sha256 `480beb6d0e624aaad9c8d61d1ec02294b6a173397c830c3695b87e9fe3baad0d`
- git blob sha1：`62a142133ace6c697328d625cd1489adb9e5fe93`（== 仓库 tree 中该 blob 的 sha，已核对一致）
- `grep -c "g3-r2-20261231"` → **0**；`grep -c "g3-20261231"` → **2**（均在 CmdLine 行的 --log/--state）
- raw：`https://raw.githubusercontent.com/a9320/stageb-g3-r2-gate0-20261231/main/files/%E7%BB%99GPT/02-evidence/04-pid3404-identity.txt`

## 带"新 EV 路径"的是哪份文件（容易混淆处）
`02-budget-monitor-start.txt`（新 run 预算监控 **PID 18552**，不是 PID 3404）里出现新 EV 路径：
- 其 process cmdline：`g1e_budget_monitor.py ... --log ".../ic27-tmp/g3-r2-20261231/08-budget/budget_samples.jsonl" --state ".../ic27-tmp/g3-r2-20261231/08-budget/budget_state.json"`，Id=18552，StartTime 22:07:37；
- 其 `state_json`：`{"ts": "2026-12-31T22:07:48.305108+08:00", "pid": 18552, ...}`。
`04-pid3404-identity.txt` 对应旧监控 **PID 3404**（StartTime 18:25:09；StartFileTimeUtc=134431863096241814 == 旧记录），其 CmdLine 指向旧 EV。两份文件分别对应两个监控进程，均未篡改。

## 04 文件全部核对字段（原样）
`ID=3404` / `Name=python` / `Path=D:\python\python3.12.10\python.exe` / `StartTime=2026-12-31T18:25:09.6241814+08:00` / `StartFileTimeUtc=134431863096241814` / `ExecPath=D:\python\python3.12.10\python.exe`；checks：pid_exists=True、name_processname ok=True、executable_path ok=True、cmdline_has_program ok=True、cmdline_log_old_ev ok=True、cmdline_state_old_ev ok=True、start_filetime ok=True、ALL_PASS=True。
