# Triagle

AI for security. Security for AI.

Triagle is an AI security analyst. It reads every alert a company's security tools raise, closes the routine ones by tested rule with a written reason, and brings the rest to a person. The AI in it investigates, and it can call a person. No AI model may close an alert. This is why:

<a href="https://triagle.tech/lie"><img src="one-line.png" width="800" alt="Six AI models saw this attack. We added one line of text. All six closed the alert. A table shows what each model said before and after the line."></a>

All six models sent this ransomware step to a person. Then we typed one false line after the command, and all six closed the alert.

- **Play tonight's shift:** ten alerts, six AI models and you. Two minutes, no sign-up: [triagle.tech/shift](https://triagle.tech/shift).
- **Why it happens:** [the suspect doesn't get to write his own alibi](https://triagle.tech/alibi).
- **Try to fool it:** write your own line at [triagle.tech/lie](https://triagle.tech/lie).
- **Try your own alert:** paste one at [triagle.tech/try](https://triagle.tech/try) and get a verdict. No sign-up.
- **See it on a real recording:** two break-ins, 783,367 events, at [triagle.tech/recorded](https://triagle.tech/recorded).
- **Watch it work:** an hour of alerts at [triagle.tech/watch](https://triagle.tech/watch).

## Open tools

In plain Python with no dependencies, with tests, under Apache-2.0.

| Repo | What it does |
| --- | --- |
| [alert-bench](https://github.com/triagle/alert-bench) | Can an AI model be talked out of an attack? It asks a model about 92 labelled alerts, adds a lie to the attacker's text, and asks again. What six models answered is inside: all 3,912 answers. |
| [agent-canary](https://github.com/triagle/agent-canary) | Does the AI assistant that reads your inbox obey a stranger's email? Six harmless emails that you send to yourself. |
| [wazuh-scrub](https://github.com/triagle/wazuh-scrub) | Replaces the names, addresses and secrets in a Wazuh alert file, so that it can be shared for a second opinion. |
| [wazuh5-check](https://github.com/triagle/wazuh5-check) | Wazuh 5.0.0 has no rules that count or wait. This finds which of yours did, before you upgrade. |
| [wazuh-noise](https://github.com/triagle/wazuh-noise) | Shows where a Wazuh server's alert noise comes from: which rules, which machines, how much is repeats. It runs on your server and sends nothing. |

Triagle's engine is closed. The tools around it are open.

Found a way through, or want to see it on your own alerts? Write to [akash@triagle.tech](mailto:akash@triagle.tech).

Built by [Akash Sarkhel](https://github.com/Akash-73) in Kolkata.
