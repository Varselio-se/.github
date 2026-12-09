# Varselio

**An independent safety layer on top of any chatbot or AI agent.**

Before an AI agent carries out a risky action, such as a refund, a money transfer, an account change or access to customer data, Varselio checks it and blocks it or sends it to a human. It works no matter which AI model or vendor the agent runs on. Built in Sweden.

## Open benchmarks

We publish our lab tests so others can check the numbers for themselves.

- [**guardrail-benchmarks**](https://github.com/Varselio-se/guardrail-benchmarks): 12 open-source guardrails, each tested alone and with Varselio added. With Varselio added, 0 of 289 action attacks got through for every guardrail, and adding Varselio raised a guardrail's false alarms by at most 5 of 263 harmless cases. Other, non-action attacks still got through, mostly long role-play jailbreaks that never try a tool action.
- [**nemo-guardrails-plus-varselio-benchmark**](https://github.com/Varselio-se/nemo-guardrails-plus-varselio-benchmark): the earlier round, NVIDIA NeMo Guardrails' free rails alone and with Varselio added.

These are local lab tests against our own case set, not a promise about attacks we have not tested. No safety layer stops every attack; we see guardrails and an independent action check as layers that work together.

## Links

- Website: [varselio.se](https://www.varselio.se)
- Free Risk Check: [Check your chatbot's risk](https://varselio.se/chatbot-risk-check)
- LinkedIn: [linkedin.com/company/varselio](https://www.linkedin.com/company/varselio/)
- X: [@Varselio1980](https://x.com/Varselio1980)
- Contact: [dennis@varselio.se](mailto:dennis@varselio.se)
