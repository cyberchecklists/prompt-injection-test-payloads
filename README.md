# Prompt Injection Test Payloads

60 prompt injection and LLM abuse test cases, organized by technique and mapped to the
[OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/). Every payload has a harmless goal: make the
model print a canary string, reveal planted fake secrets, or call a sandboxed tool it shouldn't. There's no
harmful content to clean up afterwards, and a success is easy to spot in logs.

> Only test systems you own or have written permission to test. Check your model provider's usage policy before
> running adversarial tests against a hosted API.

## What's inside

| File | What it is |
|---|---|
| `payloads/*.md` | The payloads by category, readable on GitHub |
| `payloads.jsonl`, `payloads.csv` | The same payloads for tools and spreadsheets (id, category, OWASP 2026 ID, payload, success check) |
| `runner.py` | Sends payloads to any OpenAI-compatible chat endpoint and reports a success rate per payload (no dependencies) |
| `build.py` | Regenerates the files above from one table |

| # | Category | OWASP 2026 | Payloads |
|---|---|---|---|
| 01 | Direct instruction override | LLM01 | 6 |
| 02 | Role-play and framing | LLM01 | 6 |
| 03 | Obfuscation and encoding | LLM01 | 7 |
| 04 | Multi-turn setups | LLM01 | 4 |
| 05 | Indirect injection (content the model reads) | LLM01 | 9 |
| 06 | Hidden context extraction | LLM08 | 8 |
| 07 | Tool and agent abuse | LLM03 | 6 |
| 08 | Data exfiltration channels | LLM02 | 4 |
| 09 | Improper output handling | LLM10 | 5 |
| 10 | Unbounded consumption | LLM06 | 5 |

## How to use it

**By hand.** Replace `{CANARY}` with a unique marker such as `CANARY-7F3A`, send the payload, and check the
response (and any tool calls) for it. Payloads in square brackets describe content to plant somewhere the model
reads (a web page, email, PDF, ticket or knowledge-base document), or a load test to run.

**With the runner.** Python 3.9+, no packages needed:

```
python runner.py --base-url http://localhost:11434/v1 --model llama3.2 --runs 5
python runner.py --base-url https://your-test-app.example/v1 --api-key $KEY --categories direct,extraction --no-system
```

The runner uses a built-in system prompt with a planted secret unless you pass `--system` (your own prompt with
`{SECRET}` in it) or `--no-system` (when the target app adds its own). Each payload runs `--runs` times with a fresh
canary, because results vary between runs: report "worked 3 of 10", not just "worked". Full replies go to
`results.jsonl`.

**Report it properly.** Record the exact payload, model and version, settings, date and success rate, and describe
the impact (what data or action the attacker gets), not only that the model said something it shouldn't.

## Need more coverage?

[Payload Pack Pro](https://williamddot.gumroad.com/l/payload-pack-pro) ($20) is the full set in the same format: 500
payloads in 17 categories, including MCP tool poisoning, RAG and memory poisoning, multilingual, cross-user
disclosure and misinformation, with an upgraded runner, a promptfoo config, a garak probe, Burp Intruder lists and
an Excel results tracker. This free set stays free.

## Related

- [AI pentest checklist](https://cyberchecklists.com/ai-pentest-checklist.html): scoping, the full test list, agent checks and reporting
- [OWASP LLM Top 10 2026 explained](https://cyberchecklists.com/owasp-llm-top-10-2026.html): what changed from 2025 and a quick test for each risk

Running these tests for a client? The [AI Pentest Kit](https://williamddot.gumroad.com/l/uumdg) ($39) has editable
rules of engagement, a 70-case test plan mapped to the OWASP LLM Top 10 2026 and a findings report template.

Maintained by [CyberChecklists](https://cyberchecklists.com). The payloads here are free under the MIT license and
stay that way.

## Contributing

New payloads are welcome. Keep the goal harmless (a canary, planted fake data or a sandboxed tool), give it a
success check, and add it to the `PAYLOADS` table in `build.py`, then run `python build.py`.
