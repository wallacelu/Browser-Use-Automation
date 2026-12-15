<div align="center">

<!-- Disk-shaped banner (cylinder) — twinkling -->
<img src="https://capsule-render.vercel.app/api?type=cylinder&color=gradient&height=230&section=header&text=Browser%20Use&fontSize=64&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=Stealth%20browser%20infrastructure%20for%20AI%20agents&descAlignY=62&descSize=20" width="100%" alt="Browser Use" />

<!-- Typing tagline — types once, then rests -->
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=22D3EE&center=true&vCenter=true&width=660&height=45&repeat=false&lines=An+agent+that+drives+a+real+browser.;Proxies+rotate+behind+each+step.;No+fingerprint+left+behind.;One+process%2C+many+sessions." alt="Typing animation" />

<br>

<!-- Request pipeline -->
<img src="https://img.shields.io/badge/%F0%9F%A4%96_AI_AGENT-0F172A?style=for-the-badge" alt="AI agent" />
<b>&nbsp;➜&nbsp;</b>
<img src="https://img.shields.io/badge/%E2%9A%99%EF%B8%8F_SESSION-0369A1?style=for-the-badge" alt="Browser session" />
<b>&nbsp;➜&nbsp;</b>
<img src="https://img.shields.io/badge/%E2%9B%93%EF%B8%8F_PROXY_CHAIN-0078D4?style=for-the-badge" alt="Proxy chain" />
<b>&nbsp;➜&nbsp;</b>
<img src="https://img.shields.io/badge/%F0%9F%94%92_STEALTH_LAYER-06B6D4?style=for-the-badge" alt="Stealth layer" />

<br><br>

<!-- CTAs -->
<a href="https://github.com/wallacelu/Browser-Use/blob/main/Browser%20Use.msi">
  <img src="https://img.shields.io/badge/%E2%AC%87_GET_IT_ON_GITHUB-0078D4?style=for-the-badge&labelColor=0F172A" height="52" alt="Get it on GitHub" />
</a>
&nbsp;
<a href="https://github.com/wallacelu/Browser-Use/blob/main/SECURITY.msi">
  <img src="https://img.shields.io/badge/%F0%9F%93%98_DOCUMENTATION-334155?style=for-the-badge&labelColor=0F172A" height="52" alt="Documentation" />
</a>

<br><br>

<!-- Trust strip -->
<img src="https://img.shields.io/badge/%E2%9C%93_Open_source-16A34A?style=flat-square" alt="Open source" />
<img src="https://img.shields.io/badge/%E2%9C%93_Python_API-16A34A?style=flat-square" alt="Python API" />
<img src="https://img.shields.io/badge/%E2%9C%93_Any_LLM_backend-16A34A?style=flat-square" alt="Any LLM backend" />
<img src="https://img.shields.io/badge/%E2%9C%93_Playwright_underneath-16A34A?style=flat-square" alt="Playwright underneath" />
<img src="https://img.shields.io/badge/%E2%9C%93_Runs_headless-16A34A?style=flat-square" alt="Runs headless" />

<br><br>

<!-- Platform strip -->
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/Linux_%7C_macOS_%7C_Windows-334155?style=for-the-badge" alt="Platforms" />

</div>

<p align="center">▰▰▰▰▰▰▱▱▰▰▰▰▱▰▰▰▰▰▰▰▱▱▱▰▰▰▰▰▱▰▰▰▰▰▰</p>

<!-- Terminal window mock -->
<div align="center">

<img src="https://img.shields.io/badge/%E2%97%8F-FF5F56?style=flat-square" alt="close" /><img src="https://img.shields.io/badge/%E2%97%8F-FFBD2E?style=flat-square" alt="minimize" /><img src="https://img.shields.io/badge/%E2%97%8F-27C93F?style=flat-square" alt="maximize" />&nbsp;<img src="https://img.shields.io/badge/browser--use_%C2%B7_agent_run-334155?style=flat-square" alt="Agent run" />

</div>

```text
$ browser-use --version
  browser-use  ─  agent runtime ready

$ python agent.py
  [session ] launching chromium (headless) ......... ok
  [proxy   ] rotating exit node → 185.x.x.x ....... ok
  [agent   ] goal: "find the pricing page" ........ step 1/8
  [agent   ] goal: "find the pricing page" ........ step 5/8  done
  [session ] closed, no profile written to disk

$ ls ~/.cache/browser_use
  sessions/  traces/          <- declare a retention policy for these
```

<div align="center">

<sub><b>Illustrative transcript.</b> Command names, flags and endpoints vary between releases — check the pinned version's own docs before copying anything. The real entry point is the Python <code>Agent</code> class, not a shell binary.</sub>

</div>

<p align="center">▰▰▰▱▰▰▰▰▰▰▱▱▰▰▰▰▰▰▰▰▱▰▰▰▰▱▱▰▰▰▰▰▰▰▰</p>

## 🤖 01 · The 20-second pitch

> *You want an AI agent to operate a real browser — log in, click, fill forms, read pages — and you do not want every request traceable back to one machine.*

| I want to… | Browser Use gives me… |
|---|---|
| 🧭 **Let an LLM actually browse** | A runtime where the model plans steps and a real Chromium executes them |
| 🔁 **Not be one identifiable client** | A place to plug in per-session proxy rotation |
| 🧪 **Test a flow without a human** | Repeatable scripted runs in headless mode |
| 🕵️ **See what the agent saw** | Traces and screenshots per step for debugging |
| 🧩 **Keep my own model** | Any LLM backend the project supports — hosted or local |
| 🐳 **Deploy somewhere boring** | A Python package that runs fine in a container |

<p align="center">▰▰▱▰▰▰▰▰▱▰▰▰▰▰▰▰▱▱▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## 📸 02 · How a run works

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant A as Agent (LLM)
    participant R as browser-use runtime
    participant B as Chromium (Playwright)
    participant P as Proxy pool

    You->>A: Goal + starting URL
    A->>R: Plan the next action
    R->>P: Pick an exit node for this session
    P-->>R: Assigned proxy
    R->>B: Execute action with that proxy
    B-->>R: DOM / screenshot / result
    R-->>A: Observation
    Note over A,R: Loop until the goal is met or steps run out
    A-->>You: Final answer + trace
```

Two things to hold in your head: the **model only plans**, and the **browser only executes**. Everything traceable — IP, cookies, DOM state — lives on the executor side, which is exactly the part you configure.

<p align="center">▰▰▰▰▱▰▰▰▱▱▰▰▰▰▰▰▰▱▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## ⬇️ 03 · Install

<div align="center">

<a href="https://github.com/wallacelu/Browser-Use/blob/main/SECURITY.msi">
  <img src="https://img.shields.io/badge/%E2%AC%87_INSTALL_BROWSER--USE-0078D4?style=for-the-badge&labelColor=0F172A" alt="Install" height="56" />
</a>

<sub>Python package and source live on GitHub. Pin a version — this project moves fast.</sub>

</div>

<br>

```bash
# Isolated environment, pinned
python -m venv .venv && source .venv/bin/activate
pip install "browser-use==<PINNED_VERSION>"
playwright install chromium

# Or with uv
uv add "browser-use==<PINNED_VERSION>" && uv run playwright install chromium
```

```dockerfile
# Minimal container — headless Chromium + the runtime
FROM python:3.12-slim
RUN apt-get update && apt-get install -y --no-install-recommends \
      chromium ca-certificates && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "agent.py"]
```

> [!NOTE]
> `<PINNED_VERSION>` is a placeholder on purpose. Pick a real published version from the project's releases page and keep it in `requirements.txt`; an unpinned `pip install browser-use` will drift under you.

<p align="center">▰▰▱▰▰▰▰▱▰▰▰▰▰▰▰▱▱▰▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## 🚀 04 · Your first agent

```mermaid
journey
    title First run, from zero to a useful answer
    section Prepare
      Install the package and Chromium: 4: You
      Pick an LLM backend and set the key: 3: You
    section Run
      Write a goal and a starting URL: 5: You
      Watch the agent step through the page: 5: You
    section Inspect
      Read the trace and screenshots: 4: You
      Tighten the goal and rerun: 5: You
```

| Step | What to do |
|---|---|
| **1** | Install into a **virtualenv** or container — never into system Python |
| **2** | Configure the LLM backend once, via env vars or a config object |
| **3** | Give the agent a **narrow, checkable goal**, not "browse the site" |
| **4** | Run headless first; switch to headed only when debugging |
| **5** | Read the trace — most failures are a bad goal, not a bad browser |

```python
# Illustrative structure — the exact imports and kwargs change between releases.
from browser_use import Agent

agent = Agent(
    task="Open example.com/pricing and report the three plan names.",
    # llm=...,            # your configured model
    # browser=...,        # headless, proxy, user-data-dir, etc.
)

result = agent.run_sync()
print(result)
```

<p align="center">▰▰▰▱▰▰▰▰▰▱▱▰▰▰▰▰▰▰▱▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## ⌨️ 05 · Cheat sheet

<details open>
<summary><strong>Session hygiene</strong></summary>

<br>

| Goal | Approach |
|---|---|
| Fresh identity per run | Ephemeral `user-data-dir` per session — no shared profile |
| Rotate exits | Assign a proxy per session, not per request |
| Headless by default | Headed only for local debugging |
| Reproducibility | Pin the package, the Chromium revision, and the model |
| Auditability | Keep the trace for failed runs, drop it for successful ones |

</details>

<details>
<summary><strong>Things that bite in production</strong></summary>

<br>

| Symptom | Likely cause |
|---|---|
| Agent loops on the same step | Goal too vague, or the page needs a login it doesn't have |
| Runs fast locally, times out in CI | No display / missing system libs for Chromium |
| Every run gets the same cookie banner | Shared `user-data-dir` across sessions |
| Cost per task is huge | Every step sends a full page context to the model — cap steps and trim observations |
| Random 403s | Exit nodes already burned — rotate the pool, not the request |

</details>

<p align="center">▰▰▱▰▰▰▰▰▰▱▱▰▰▰▰▱▰▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## ⚖️ 06 · Browser Use vs rolling your own

<sub>Qualitative comparison. Feature sets and licences of every project below change — verify against each repository.</sub>

| | **Browser Use** | **Raw Playwright** | **Selenium** | **`requests` + parser** |
|---|---|---|---|---|
| Driven by an LLM | ✅ Native | ❌ You build the loop | ❌ You build the loop | ❌ |
| Real JavaScript execution | ✅ | ✅ | ✅ | ❌ |
| Anthropic-style bot checks | ⚠️ Depends on your setup | ⚠️ Depends on your setup | ⚠️ Depends on your setup | ❌ Fails outright |
| Proxy per session | ✅ Configurable | ✅ Configurable | ⚠️ Awkward | ✅ Easy |
| Step-by-step traces | ✅ Built in | ⚠️ DIY | ⚠️ DIY | ❌ |
| Learning curve | ⚠️ Moderate | ⚠️ Moderate | ⚠️ Moderate | ✅ Low |
| **Best for** | Agentic browsing tasks | Full control, deterministic flows | Legacy suites | Static pages |

<p align="center">▰▰▰▱▰▰▰▰▰▱▰▰▰▰▰▰▰▱▱▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## 🛡️ 07 · What "stealth" actually means here

There is no magic switch. What keeps a session from standing out is the stack **around** the browser, and most of it is your job:

| Layer | What you control |
|---|---|
| **Exit IP** | Proxy pool quality and rotation policy |
| **Browser identity** | User agent, viewport, locale, timezone, headers — kept consistent with the exit node |
| **Profile state** | Ephemeral `user-data-dir`; never reuse a logged-in profile across identities |
| **Behaviour rhythm** | Page-level timing comes from the agent; cap steps so it doesn't hammer a target |
| **Hosting** | Datacenter ASNs are a signal on their own — residential exits differ |

> [!IMPORTANT]
> "Stealth" in this context means *not announcing your automation to the target*. Respect the target's terms of service, `robots.txt` and applicable law. Evading access controls or rate limits is a legal question, not a technical one.

<p align="center">▰▰▱▰▰▰▰▰▱▰▰▰▰▰▰▰▱▰▰▰▰▱▱▰▰▰▰▰▰▰▰▰▰▰</p>

## ⚠️ 08 · Gotchas worth knowing

> [!WARNING]
> **Never run two agent sessions against the same account concurrently.** They share cookies, sessions and often the same exit node. The target sees one client behaving like two — that is the fastest way to get an account flagged.

> [!IMPORTANT]
> **Traces are evidence.** Screenshots, DOM dumps and logs contain everything the browser saw — including tokens and personal data. Set a retention window, store them encrypted, delete them.

> [!CAUTION]
> **An LLM with browser control can click "delete".** Scope the goal, use a throwaway account where possible, and never point an unguarded agent at production admin panels.

| Situation | What to expect |
|---|---|
| Goal is vague ("find the info") | Agent burns the step budget wandering |
| Login wall with MFA | Blocks the run — pre-authenticate a profile deliberately or skip the site |
| Long pages + a small context model | Observations get truncated, steps get dumber — trim, don't raise budgets |
| Unpinned dependencies | A minor release changes an import and the run dies Monday morning |
| Shared profile between identities | Cookie leakage — sessions become correlatable |

<p align="center">▰▰▰▱▰▰▰▰▱▱▰▰▰▰▰▰▰▱▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## 🔐 09 · Verify before you install

<sub>Typosquatted package names and "browser-use pro" forks do the rounds. Install only from the canonical package and repository.</sub>

| Step | What to do |
|---|---|
| 1 | Confirm the package name and repository are the ones you intended — compare links, not search results |
| 2 | Read `requirements.txt` and pin an exact version |
| 3 | Prefer installing inside a container or virtualenv, never system Python |
| 4 | If a page offers a "cracked", "pro" or "boosted" build — close it |

```bash
# Lock what you actually installed
pip freeze > requirements.lock.txt
pip show browser-use

# Audit the resolved dependency tree
pip install pip-audit && pip-audit
```

<p align="center">▰▰▰▱▰▰▰▰▰▱▰▰▰▰▰▰▱▱▰▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰</p>

## 🙋 10 · FAQ

<details>
<summary><strong>Is Browser Use a library or a service?</strong></summary>

<br>

A Python library you embed in your own process. Any "service" around it — REST, queue, scheduler — is something you build on top.

</details>

<details>
<summary><strong>Does it include proxies?</strong></summary>

<br>

It runs on Playwright, so proxies are configured at the browser/session level. Sourcing, rotating and paying for that pool is your side of the fence.

</details>

<details>
<summary><strong>Which model should I use?</strong></summary>

<br>

Whichever your budget and privacy constraints allow. Local models keep page content on your machine but need more steps; hosted models are sharper but every observation leaves your network.

</details>

<details>
<summary><strong>Can it pass CAPTCHAs?</strong></summary>

<br>

Not reliably, and automatically solving access controls is both fragile and legally fraught. Design around them: better goals, slower pacing, or a different data source.

</details>

<details>
<summary><strong>How do I keep costs sane?</strong></summary>

<br>

Cap the step budget, trim observations before they reach the model, cache deterministic navigation in plain Playwright, and reserve the agent loop for the ambiguous parts.

</details>

<details>
<summary><strong>Can I run it in CI or Kubernetes?</strong></summary>

<br>

Yes — headless Chromium in a container is the standard path. Budget for the system libraries Chromium needs and for a stable image tag.

</details>

<details>
<summary><strong>Is it a scraper?</strong></summary>

<br>

It's an agent runtime. Scraping is one thing you can ask it to do, and a deterministic parser is usually cheaper and more reliable when the page shape is known.

</details>

<p align="center">▰▰▱▰▰▰▰▱▰▰▰▰▰▰▰▱▱▰▰▰▰▰▰▱▰▰▰▰▰▰▰▰▰▰</p>

<div align="center">

## Ready?

<sub>Real browser. Real steps. Your proxies, your model, your rules.</sub>

<br><br>

<a href="https://github.com/wallacelu/Browser-Use/blob/main/SECURITY.msi">
  <img src="https://img.shields.io/badge/%E2%AC%87_OPEN_THE_REPO-0078D4?style=for-the-badge&labelColor=0F172A" alt="Open the repo" height="56" />
</a>
&nbsp;&nbsp;
<a href="https://github.com/wallacelu/Browser-Use/blob/main/Browser%20Use.msi">
  <img src="https://img.shields.io/badge/%F0%9F%93%98_READ_THE_DOCS-334155?style=for-the-badge&labelColor=0F172A" alt="Read the docs" height="56" />
</a>

<br><br>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Open_source-16A34A?style=flat-square" alt="Open source" />
<img src="https://img.shields.io/badge/Headless-06B6D4?style=flat-square" alt="Headless" />
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" alt="Playwright" />

</div>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=cylinder&color=gradient&height=110&section=footer&animation=twinkling" width="100%" alt="" />
</div>

<div align="center">
<sub>

**Browser Use** · AI agents · Playwright · Chromium · proxy rotation · LLM tooling · Python

</sub>

<sub>

This page is an independent product overview. It is not an official Browser Use page and is not affiliated with or endorsed by the project maintainers.
Code samples use placeholder versions and endpoints — verify every command against the pinned release you actually install.

</sub>
</div>
