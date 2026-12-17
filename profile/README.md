# Triagle

Triagle reads security alerts, closes the routine ones by tested rule with a written reason, and brings
the rest to a person.

- **Try it:** paste one alert at [triagle.tech/try](https://triagle.tech/try) and get a verdict. No sign-up.
- **Watch it:** an hour of alerts, worked through, at [triagle.tech/watch](https://triagle.tech/watch).

## Open tools

Each is one Python file with no dependencies, with tests, under Apache-2.0.

| Repo | What it does |
| --- | --- |
| [wazuh-scrub](https://github.com/triagle/wazuh-scrub) | Replaces the names, addresses and secrets in a Wazuh alert file, so it can be shared for a second opinion. |
| [wazuh-noise](https://github.com/triagle/wazuh-noise) | Shows where a Wazuh server's alert noise comes from: which rules, which machines, how much is repeats. It runs on your server and sends nothing. |
| [alert-bench](https://github.com/triagle/alert-bench) | Scores a decision model, or any other yes/no judge, on your own labelled alerts. |

Triagle's engine is closed. The tools around it are open.

Built by [Akash Sarkhel](https://github.com/Akash-73).
