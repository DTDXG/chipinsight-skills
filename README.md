# IC Price Trends, Stock & Pin-to-Pin Lookup (`chip-part-lookup`)

[![Agent Skills](https://img.shields.io/badge/Agent_Skills-SKILL.md-0f766e)](https://agentskills.io)
[![Zero Dependencies](https://img.shields.io/badge/Python_3-Zero_Dependencies-2563eb)](#quick-install)
[![Parts Tracked](https://img.shields.io/badge/Active_ICs-95%2C000%2B-059669)](https://chip.suntaim.com)

Open-source **AI Agent Skill** for hardware engineers, embedded developers, FAE, and electronics procurement teams.

Query real-time **semiconductor market signals**, **12-month price percentiles**, **supply-demand tightness alerts**, and **active China Pin-to-Pin (P2P) cross-references** across **95,000+ active IC parts** (TI, ST, ADI, Infineon, NXP, Maxim, ONSEMI, Linear, etc.) — **zero API key required, zero third-party Python dependencies**.

> Powered by **[ChipInsight / 芯数洞察](https://chip.suntaim.com)** · [Daily Market Pulse](https://chip.suntaim.com/daily) · [Free 100-Part BOM Checker](https://chip.suntaim.com/bom) · [Weekly Reports](https://chip.suntaim.com/reports)

---

## Quick Install

### Via `skills.sh` (Claude Code, Cursor, Codex, Antigravity, OpenClaw, Windsurf, etc.)
```bash
npx skills add DTDXG/chipinsight-skills
```

### Manual Clone
```bash
git clone https://github.com/DTDXG/chipinsight-skills.git
# Copy skills/chip-part-lookup into your agent's skills directory:
# e.g. ~/.claude/skills/chip-part-lookup or ~/.agents/skills/chip-part-lookup
```

---

## Included Skill: `chip-part-lookup`

### What It Can Do
1. **Single IC Market & Cross-Reference Lookup** (`part <MPN>`):
   - Modeled reference price range & 7-day price/stock trend
   - **12-month historical price range, amplitude & percentile** (auto-filters flat-price false positives)
   - Objective supply-demand status (`供需偏紧` / `高位/可替` / `行情平稳`) with exact quantitative triggers
   - Active **China Pin-to-Pin (P2P)** alternatives with package & estimated cost-down spread
2. **Quick 5-Part BOM Screening** (`bom <MPN1> <MPN2> ...`):
   - Screen up to 5 parts in one command to surface tight-supply risks and China P2P savings.

### Example Prompts
- *"Check 12-month price percentile and China Pin-to-Pin alternatives for `STM32F103RCT6`."*
- *"Is `LT1082CN8#PBF` currently experiencing supply tightness?"*
- *"Quick BOM check for `STM32F103C8T6`, `STM32F103RCT6`, `TPS5450DDAR`, `LT1082CN8#PBF`, `TPS7A3901DSCR`."*
- *"查一下 `STM32F103RCT6` 的 12 个月价格分位和在产国产 Pin-to-Pin 替代型号。"*

### Example Output
```text
## STM32F103RCT6 行情与国产替代速查（数据截至 2026-12-12）
- 主品牌 / 品类：ST/意法 / MCU
- 当前行情状态：存在显著在产国产 Pin-to-Pin 价差
- 估算参考价：~¥8.76（7日变化 0.00%）
- 近 12 个月价格水位：~¥7.88 ~ ~¥10.90（当前处 29% 分位，12M 振幅 38.3%，覆盖 12 个月）
- 替代库覆盖：共收录 65 个替代参考（其中 Pin-to-Pin 原位替代 2 个）

| 替代料号 | 品牌 | 产地 | 替代等级 | 封装 | 估算参考价 | 预估价差 |
|---|---|---|---|---|---:|---:|
| GD32F303RCT6 | GD(兆易创新) | 中国 | pin to pin | LQFP-64 | ~¥4.42 | -49.5% |
```

---

## Need 100-Part Excel BOM Audit, EOL Checks, or Full-Market Radars?
- **Web BOM Checker (Free up to 100 parts after sign-in)**: https://chip.suntaim.com/bom
- **Daily Semiconductor Market Pulse (6-OEM Breadth & 3-Day Consecutive Movers)**: https://chip.suntaim.com/daily
- **ChipInsight Pro Skill (Excel BOM Audit + RMB Savings Calculator + EOL Warnings + Reverse China P2P Sales Leads)**: Available on Tencent WorkBuddy Skill Marketplace (search `芯片价格趋势·BOM审计与国产替代Pro`).

---

## Privacy & Security
- `scripts/chip_lookup.py` uses **Python 3 standard library only** (`urllib.request`, `json`, `argparse`).
- Makes **read-only HTTPS GET/POST requests** exclusively to public endpoints on `https://chip.suntaim.com/api/public/*`.
- No API keys, no local file exfiltration, no telemetry.

## License
MIT
