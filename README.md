# znk-adjudicate

ZNK adjudication API in one command: **B-rep geometry + 20 three-state rules + a recomputable evidence pack**.

Zero dependencies. Node >= 18.

## 60 秒上手（三步看到结果）

### ① 装 Node（已装可跳过）

```bash
node --version      # 需要 >= 18
```

> **装机提示**：若提示 `'node' is not recognized` / `command not found`，是 Node 没装或没进 PATH，
> 不是本包坏了。装好 Node 再继续。

### ② 一条命令

```bash
npx -y --package=znk-mcp@0.1.11 znk-adjudicate
```

### ③ 看到结果

1 秒左右打印 20 条三态判定（`allow` / `reject` / `cannot_judge`）加一个可复算的证据包：

```
== 4/5 判定结果 ==
  汇总: allow=15  cannot_judge=5  excluded=0  reject=0
  规则数: 20
    manufacturing/min_wall_thickness              allow         applicable
    quality/non_manifold                          allow         applicable
    ...
== 5/5 证据包 ==
    === SELFCHECK PASS ===
```

**耗时**（本机实测，Node 24.19.0 / npm 11.17.0 / 全新目录 + 全新 npm 缓存）：

| 场景 | 实测 |
|---|---|
| 首次运行（全新缓存，含下载） | **10.6 秒** |
| 再次运行（缓存已热） | **4.3 秒** |
| 其中判定本身 | 约 0.5 秒 |
| 装好本机内核后 `--local` | **0.3 秒**（见下方「本地内核模式」） |

> 首次会慢一些，因为 `npx` 要下载 `znk-mcp` 包（约 83 KB）。这是一次性的，之后有缓存。

**不需要注册，不需要 API key，不需要配置。**

> **为什么命令这么长？** `znk-adjudicate` 这个包名目前**尚未单独发布到 npm**，
> 现阶段通过已发布的 `znk-mcp` 包提供同名命令。请不要照抄 `npx -y znk-adjudicate`
> —— 那个名字现在会返回 404。

## 前置条件

两种用法要求不同，请按需看：

| 用法 | 前置条件 |
|---|---|
| **远端 demo**（第一屏那条命令） | 只要 Node >= 18 + 能联网。**不需要账号** |
| **本地离线模式**（`--local`） | 除 Node 外，**需要本机有 ZNKernel-II 内核二进制 `znk2_cli`**（专有许可，需单独获取，不随本 CLI 分发） |
| 远端查自家文件 | Node + 联网 + 账号（见下节） |

## 本地模式：不联网、不调我方服务器

> **⚠️ 发布状态（诚实声明，2026-12-08 实测）**：`--local` 已在本仓库 `bin/znk.js`
> 实现并验证通过，但**尚未发布到 npm**。当前 npm 上最新的 `znk-mcp@0.1.11`
> 内的命令**没有** `--local`/`--remote` 参数（实测：对该版本二进制 grep `local` 零命中）。
> 想现在就用本地模式，请从本仓库直接跑：
>
> ```bash
> node bin/znk.js my-part.step --local
> ```
>
> 等含该功能的版本发布后，`npx -y --package=znk-mcp@<新版本> znk-adjudicate ... --local` 才可用。

本机有内核 `znk2_cli` 时，可以**完全离线**判定，不联网、不注册、不调我方服务：

```bash
node bin/znk.js my-part.step --local      # 仓库内直跑（当前可用）
npx -y --package=znk-mcp@0.1.11 znk-adjudicate my-part.step --local   # 发布后可用
```

实测（内核 2.59.0，C01 样例 23444 B）：**20 条三态判定 0.27–0.34 秒**，
与远端同一份输入的结果**逐条完全一致**（allow=15 / cannot_judge=5 / reject=0）。

**路由规则**

| 情况 | 行为 |
|---|---|
| 给文件 + 检测到本机内核 | 自动走**本地**（离线） |
| 给文件 + 没有本机内核 | 自动走**远端**（需账号） |
| 只跑官方样例（不带文件） | 必须走**远端**（样例从远端取） |
| `--local` | 强制本地；找不到内核则报错退出（码 `2`），**不会**偷偷改走远端 |
| `--remote` | 强制远端，忽略本机内核 |

**内核怎么找**（按顺序，先中先用）：

1. `ZNK2_CLI` 环境变量 —— 指了但不可执行会**直接报错**，不会偷偷换成别的版本
2. 当前工作目录下的 `znk2_cli(.exe)`
3. `PATH` 里的 `znk2_cli(.exe)`
4. `ZNK2_HOME` 下的 `dist-<版本>/`（版本号大的优先，非 `dist-<版本>` 的目录跳过）
5. 都没有 → 明确报错并给出安装指引，退出码 `2`

### 「零依赖 / 离线」到底成立到什么程度（三句话，不许合并）

1. **本 CLI 本身零依赖** —— 成立：`dependencies: {}`，只用 Node 内置模块。
2. **有内核的人可以离线跑** —— 成立：`--local` 全程不发起任何网络连接（已有实测审计，见下）。
3. **所有人下载就能离线跑** —— **不成立**：内核 `znk2_cli` 是专有软件、需单独获取，不在本包内。
   没有内核的用户请走上面的远端 demo。

**本地模式的证据**：输出目录下两份文件 ——
`verdicts.json`（归一后的判定）和 `kernel.json`（内核实测原始 JSON，含 sha256），
可离线复算。本地模式**不含**远端证据包的 `core_digest`（那是远端管道的产物，本地不做假造）。

## 免密 demo 的边界

`npx` demo 只跑官方样例 `C01-flange.step`，走我方只读通道：

- 只读，**不接受任意上传**（上传走 `/api/v1/jobs` 且需账号）
- 每 IP 限流 **6 次/分钟、60 次/小时**
- 服务器不可达时退出码 `3` 并给出 `[FAIL] 连不上 ...` 提示

What you see, step by step:

```
== 1/5 服务在线 ==     service health + rate-limit policy
== 2/5 免密 demo ==    job submitted on the read-only demo endpoint
== 3/5 等待判定 ==     polling until status=done
== 4/5 判定结果 ==     20 verdicts: allow / reject / cannot_judge
== 5/5 证据包 ==        evidence.json written locally + SELFCHECK PASS/FAIL
```

The client recomputes `core_digest` locally from the evidence pack. A third party
can re-verify the same `evidence.json` with `verify_evidence.py` without calling
our service.

## Your own files

Your own STEP / STL / DXF files need an account (HTTP basic auth):

1. Email **huishanzhao@126.com**, subject `申请 ZNK 判定 API 账号` (apply for a ZNK
   adjudication API account). You get an account back within 1 business day.
2. Set the credentials: `set ZNK_USER=<user>` and `set ZNK_PASS=<password>`
   (use `export` on bash).
3. Re-run with your file:

```bash
npx -y --package=znk-mcp@0.1.11 znk-adjudicate my-part.step     # STEP / STL -> 20 3D rules
npx -y --package=znk-mcp@0.1.11 znk-adjudicate drawing.dxf      # DXF       -> 8 2D drawing rules
```

## What you get

| Item | Description |
|---|---|
| 20 rules | `manufacturing/*`, `quality/*`, `assembly/*`; three states `allow` / `reject` / `cannot_judge` |
| Evidence pack | `evidence.json` containing `core_digest`; the client recomputes it locally (SELFCHECK PASS/FAIL) |
| Third-party recompute | Hand `evidence.json` to the other side and re-verify with `verify_evidence.py`, independent of our service |

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `ZNK_BASE` | `https://47.117.38.142` | API root |
| `ZNK_USER` / `ZNK_PASS` / `ZNK_AUTH` | — | basic auth for your own files (`ZNK_AUTH='u:p'`) |
| `ZNK_PARAMS` | — | 3D params JSON, e.g. `{"process":"machining","material":"steel"}` |
| `ZNK_INSECURE` | — | `1` = skip certificate verification (when the cert is not set up yet) |
| `ZNK_OUT` | `<tmp>/znk-<job_id>` | where the evidence pack is written |
| `ZNK2_CLI` | — | 本机内核 `znk2_cli` 的完整路径（本地模式优先用它） |
| `ZNK2_HOME` | — | 内核根目录，会在其 `dist-<版本>/` 下找 `znk2_cli` |
| `ZNK2_LICENSE_FILE` | — | **本地模式必需**：内核许可证文件路径，缺了内核返回 `1004 license required` |

> ⚠️ **本地模式除了内核二进制，还必须有内核许可证（`ZNK2_LICENSE_FILE`）。**
> 只装了 `znk2_cli` 而没有许可证时，本地判定会失败退出（退出码 `5`，内核码 `1004`）；
> 这不是本 CLI 的 bug，也不是"内核没找对"。此时请改用远端 demo。

## Exit codes

`0` ok / `2` missing dependency / `3` unreachable / `4` rate limited / `5` adjudication failed / `6` bad argument or credentials

## Scope and disclaimer

Screening only. It does not judge tolerance, precision, strength or process sign-off.
`cannot_judge` and `not_applicable` are **not** `allow`. The authoritative result is
the kernel JSON plus human sign-off.

## License

Apache-2.0 for this client package. The ZNKernel-II kernel is **not** covered by that
license: it is proprietary and licensed separately. See `NOTICE`.
