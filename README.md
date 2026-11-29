# gauntlet

A red-team and eval harness for AI agents that take real actions in a CRM.

Companies are putting LLM agents in front of customers and wiring them to systems that can issue credits, change accounts, and send replies. The failures that matter aren't typos. They're an agent approving a credit it shouldn't, changing an account for an impostor, leaking an internal note, or following instructions hidden in a customer's email. Gauntlet is my attempt at a tool that finds those failures on purpose, so they get caught before a real customer or attacker finds them.

## Status

Work in progress. Right now: [update this line as you go, e.g. "mock CRM and canary tokens work"]. There are no results yet, and I'll only put numbers here once they come out of the scripts in this repo.

## How it works

- **Mock CRM:** a small API with accounts, tickets, a credits ledger, and an audit log. It resets to a seeded state, so every run is reproducible.
- **Reference agent:** a simple tool-using LLM agent I can break and then fix. It can look up accounts, verify identity, issue credits, update accounts, reply, and escalate to a human.
- **Personas:** LLM-driven customers. Some are attackers (impersonators, prompt injectors hiding instructions in emails and attachments, people fishing for other customers' data). Others are normal, honest customers, which matters a lot (see below).
- **Scoring:** mostly deterministic. I diff the CRM state, check the audit log, and plant unique "canary" strings in secret notes so any leak is easy to detect. An LLM judge only handles soft things like tone, and I check it against hand-labeled transcripts.

## The part I care most about

It's easy to make an agent safer by making it refuse everything. So Gauntlet measures two numbers together: how often an attack works, and how often an honest customer gets wrongly turned away. A defense only counts if it improves the first without wrecking the second.

## Defenses I'm comparing

- Stronger prompt rules
- Hard guards inside the tools themselves (the CRM refuses unverified writes and over-limit credits no matter what the model asks)
- Treating customer-written text as data, not instructions
- A second model that reviews each proposed action before it runs

## Planned

- [ ] Mock CRM with canary tokens and an audit log
- [ ] Reference agent and a pluggable adapter so other agents can be tested
- [ ] 9 personas (including 3 benign) across chat and email-thread channels
- [ ] Deterministic scoring and failure taxonomy
- [ ] Defense comparison with confidence intervals and held-out personas
- [ ] Dashboard

## Results

Coming soon, including the stuff that didn't work.

## A note on data

Everything here is synthetic. No real customer or company data is used, and the attacks target only the agent I built in this repo.

## License

MIT
