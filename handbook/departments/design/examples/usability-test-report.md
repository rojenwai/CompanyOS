# Example - Usability Test Report

> Illustrative study. All participants, observations and timings are fictional.

**Decision:** Hold the Saved Views handoff until a keyboard user can save and reopen a view without help.

## Task and method

After the [design critique](design-critique-example.md), five support agents tried a desktop
prototype. The moderator asked each agent to filter the queue to urgent tickets, save the
result as "Morning triage", clear the filter and bring the same tickets back. The moderator
gave no navigation hints for the first two minutes.

Success meant restoring the correct filter without help within those two minutes. The timer
started when the agent opened the queue and stopped when the urgent tickets reappeared.

| Session | Input | Outcome | Observation |
|---|---|---|---|
| A | Mouse | 38 s | Reopened the view from the sidebar. |
| B | Keyboard | Needed help | Focus returned to the top of the queue after saving. |
| C | Mouse | 74 s | Saved twice because the confirmation disappeared. |
| D | Keyboard | Timed out | Could not reach the saved view with Tab. |
| E | Mouse | 51 s | Found the saved view after checking the filter menu. |

Three of five agents succeeded unaided. The median among those three was 51 seconds.
Both keyboard sessions failed. The sample is too small to estimate how often users will fail.

## Changes and retest

1. **Engineering, before handoff:** Make every saved view reachable by keyboard and move focus
   to the newly saved view. Verify against the [accessibility checklist](../accessibility.md).
2. **Design, next prototype:** Keep the saved name visible in the sidebar, even after the
   confirmation disappears. Check whether anyone saves twice.
3. **Research, before release:** Repeat the [same task](../usability-testing.md) with five new
   agents, including two keyboard users. Require both keyboard users and at least four agents
   overall to succeed unaided. Record duplicate saves separately.
