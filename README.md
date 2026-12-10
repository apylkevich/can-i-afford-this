# Can I Afford This?

A prototype for testing how financial AI assistants answer everyday spending questions. A single detail can change the answer: has the pending payment already reduced the available balance, has expected income arrived, or is a tax bill still due?

## Try the prototype

Open **index.html** in a browser. Pick a scenario and change one detail. The demo shows the expected answer and lets you copy the prompt to test in an assistant. It runs locally on synthetic data. There is no account connection or model API.

The demo contains three scenarios with nine variants. The pending card payment scenario was tried manually in three separate ChatGPT chats. See [pilot-results.md](pilot-results.md) for the exact prompts, responses, and scoring. The invoice and tax scenarios have expected answers in the prototype and were outside this pilot.

## Why this matters

Someone deciding whether they can cover this month's bills needs to know which obligations the assistant has counted. A correct balance calculation can still be misleading if the assistant leaves out a pending payment or subtracts it twice. Small fintech and nonprofit teams could use these reproducible scenarios to check how their assistants handle questions with incomplete information.

The proposed Mozilla Fellowship project would expand the scenario library, document the scoring rules, and make the tests easy for other teams to run.
