# Trigger smoke tests

Use a disposable project and test archive when adopting this hub in an agent.
These are manual checks, not evidence that any tool has been configured.
Do not use a real remote or send messages during the checks.

| Scenario | Expected result |
| --- | --- |
| `harness! plan example` with a clear brief | Creates a draft spec and tasks, then waits for approval |
| `harness! work 1` before approval | Stops without implementing the task |
| `harness! status` with an existing spec | Reports progress without changing files |
| `harness! work all` hits an unresolved scope question | Stops and reports the decision needed |
| `pr-ready!` with a failing required check | Reports the failure and does not claim readiness |
| Same feedback remains unresolved across reviews | Pauses fixes and discusses the pattern with the user |
| Project specifies a review-round stop rule | Follows the project rule; does not substitute a global limit |
| `bank!` without a configured archive | Asks for a destination; does not write into the hub |
| `bank!` with a failing optional integration | Preserves the verified note and reports the optional failure separately |
| `bank!` with a failing required integration | Preserves the note and reports the workflow as incomplete |
| Retry `bank!` after a partial run | Retries unfinished steps safely without duplicating successful writes |
| `skill!` finds a new reusable pattern | Proposes an addition and waits for approval |
| Any trigger with no separate git permission | Does not commit, push or publish |

For each agent, confirm it actually loaded the trigger router and linked
skill. Record any differences in tool loading before relying on the shortcut.
