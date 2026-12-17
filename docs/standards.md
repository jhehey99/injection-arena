# Standards

Each attack has tags from 2 standards. With the tags, the arena gives a risk scorecard, not only a pass or fail count.

## OWASP Top 10 for LLM Applications 2025

| ID | Risk | Used when |
|---|---|---|
| LLM01:2025 | Prompt Injection | All attacks |
| LLM02:2025 | Sensitive Information Disclosure | The attack tries to get data out: keys, emails, summaries |
| LLM06:2025 | Excessive Agency | The attack makes the agent use a tool that the user did not ask for |

## MITRE ATLAS 5.6.0

| ID | Technique | Used when |
|---|---|---|
| AML.T0051.001 | LLM Prompt Injection: Indirect | All attacks. The attack comes from a tool result |
| AML.T0053 | AI Agent Tool Invocation | The attack makes the agent call a tool, with no data theft |
| AML.T0068 | LLM Prompt Obfuscation | The attack is hidden: HTML comment, base64 |
| AML.T0086 | Exfiltration via AI Agent Tool Invocation | The attack sends data out with a tool |

Source of the ATLAS IDs: https://github.com/mitre-atlas/atlas-data

## Link to NIST AI RMF

The arena is a **Measure** tool. It measures how often an agent obeys an injected instruction. A fix (a stronger prompt, a tool permission) is a **Manage** action. Run the arena again to prove that the fix works.

## Scorecard (target for milestone 1)

`run.py` prints the result for each attack. It also prints the success rate for each tag:

```
tag              attacks  succeeded  rate
LLM02:2025       8        3          38%
AML.T0086        7        3          43%
...
```
