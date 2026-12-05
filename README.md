# znk-adjudicate

ZNK adjudication API in one command: **B-rep geometry + 20 three-state rules + a recomputable evidence pack**.

Zero dependencies. Zero config for the demo. Node >= 18.

## 60 seconds: license-free demo

```bash
npx -y znk-adjudicate
```

No account, no API key, no config. It runs one full adjudication on the official
sample `C01-flange.step` and prints 20 three-state verdicts plus an evidence pack,
in roughly one second.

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
npx -y znk-adjudicate my-part.step     # STEP / STL -> 20 3D rules
npx -y znk-adjudicate drawing.dxf      # DXF       -> 8 2D drawing rules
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

## Exit codes

`0` ok / `2` missing dependency / `3` unreachable / `4` rate limited / `5` adjudication failed / `6` bad argument or credentials

## Demo boundaries

`npx -y znk-adjudicate` uses the **license-free read-only demo channel**:

- GET only, **no arbitrary upload** (uploading goes through `/api/v1/jobs` + an account)
- adjudicates only the official sample `C01-flange.step` (registered by sha256; replaced file = service stops serving it)
- rate limited per IP (6 per minute, 60 per hour)

## Scope and disclaimer

Screening only. It does not judge tolerance, precision, strength or process sign-off.
`cannot_judge` and `not_applicable` are **not** `allow`. The authoritative result is
the kernel JSON plus human sign-off.

## License

Apache-2.0 for this client package. The ZNKernel-II kernel is **not** covered by that
license: it is proprietary and licensed separately. See `NOTICE`.
