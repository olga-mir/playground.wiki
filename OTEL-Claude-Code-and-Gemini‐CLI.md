I've finally set OTEL for both my Claude Code and Gemini CLI sending telemetry to GCP

It's easy, 5 lines of env vars config.

https://code.claude.com/docs/en/monitoring-usage

https://geminicli.com/docs/cli/telemetry/

# Introduction

With a little bit of tinkering, primarily about auth and connection to my GCP project, it was up and running very quickly, showing up in traces. 

Even though `service.name` attribute is set for gemini spans as well, something is still missing, so the second line in the services after `claude-code` is gemini-cli.

<img style="max-width: 750px; height: auto;" alt="trace-explorer-annotated" src="https://github.com/user-attachments/assets/5bf82bb3-cccb-4120-b959-898fcd5e2b8c" />


## Looking inside trace

Both traces are fairly simple, linear task. Not sure why Gemini appears indented while Claude looks streamlined. Both feel correct in their own right, but Claude's is definitely easier on the stomach.

Claude Code:


<img style="max-width: 750px; height: auto;" alt="otel-claude-code-trace" src="https://github.com/user-attachments/assets/f4390554-b227-4abe-99b0-08936a02dd61" />


gemini-cli:


<img style="max-width: 750px; height: auto;" alt="logs-otel-gemini-cli" src="https://github.com/user-attachments/assets/e90c3d57-2f96-49c3-9f2a-41e5105af721" />

## Observability Analytics

<img style="max-width: 750px; height: auto;" alt="cost-query-sql" src="https://github.com/user-attachments/assets/42139cb5-9133-4796-a05f-f1b479d534d4" />

cross-platform queries will be fun. nothing similar in the content.


## 3 pillars - Traces, Logs and Metrics

Easy to navigate from one form to another. 

<img style="max-width: 750px; height: auto;" alt="Screenshot 2026-04-19 at 10 47 03 am" src="https://github.com/user-attachments/assets/42c9679b-4ac3-4c74-a48b-8743ec7604f4" />



## Misc

gemini is often doing some "experiments" not sure what that is yet, but I am all for experiments too! 89 of them in many cases:

<img style="max-width: 400px; height: auto;" alt="Screenshot 2026-04-19 at 10 48 27 am" src="https://github.com/user-attachments/assets/e2ba3aaf-4647-49e1-a6ab-de8dd566f018" />

### Complexity rating.

The gemini-cli task in this trace was to create implementation plan for https://github.com/olga-mir/playground/issues/70 which is a big refactor for this project. Interesting that the range was capped to 90, despite code rubric scale is 0-100.

System prompt that led me find this code: https://github.com/google-gemini/gemini-cli/blob/8573650253888a252500856e240385ff8a2553c8/packages/core/src/routing/strategies/numericalClassifierStrategy.ts#L46

<img style="max-width: 750px; height: auto;" alt="Screenshot 2026-04-19 at 12 38 54 pm" src="https://github.com/user-attachments/assets/20d24c45-227f-4055-8546-1d648f53fbf3" />


Outcome and reasoning: 


<img style="max-width: 750px; height: auto;" alt="Screenshot 2026-04-19 at 12 38 41 pm" src="https://github.com/user-attachments/assets/a87566ab-c800-41d5-b026-c57223ed6121" />


## And yes, `yaml` is a Programming Language!

<img style="max-width: 500px; height: auto;" alt="yaml-programming-language" src="https://github.com/user-attachments/assets/c73b5aa3-18a5-4e64-a0f1-38ca5cb11782" />

