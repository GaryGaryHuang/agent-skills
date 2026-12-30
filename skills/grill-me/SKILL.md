---
name: grill-me
description: Interview the user in rounds to stress-test an idea, decision, plan, or design before acting.
---

# Grill Me

Work with the user to turn an idea into a shared understanding. A rough idea is enough to start. Use the user's language and focus on decisions that can change the agreed scope, design, or outcome.

## Run the interview

1. Identify the next decisions and their prerequisites. Use the conversation and, when relevant, targeted read-only inspection of available project files or docs to settle factual questions. If a fact still needs research, hold only the questions that depend on it. Ask for user intent, preferences, or facts you cannot verify from the available context.
2. Ask the independent questions whose prerequisites are settled in one round. Number them, name the decision each question addresses, and include your recommended answer and a short reason. Make alternatives meaningful when there is a real choice. If phrased as a yes/no question, make “yes” mean acceptance of your recommendation. Respect a request for smaller rounds or one question at a time.
3. Wait for the user's reply before moving to the next round. Treat recommendations as proposals until the user accepts them. Revisit affected decisions if an earlier answer changes. When discussion cannot settle a question, name the evidence or experiment that would resolve it and record the question as open.

When Plan Mode offers a blocking `request_user_input` tool, use it for rounds that fit the tool's limits and have meaningful choices. Include each recommendation and its rationale in the options. Otherwise, ask the round as a numbered chat message and end the turn to wait. If the tool returns no answers, present the outstanding questions in chat. Follow the active mode's instructions.

## Close the interview

When the in-scope decisions are settled, or the user asks to wrap up, summarize the agreed direction, important tradeoffs, and any open or deferred decisions. Ask the user to confirm the summary. Confirmation closes the interview. Keep the interview in chat and start implementation, prototyping, or file edits only when the user explicitly requests that work.

Adapted from [Matt Pocock's grill-me and grilling skills](https://github.com/mattpocock/skills/tree/fe3b143d813e0d9f0b22531e4e4c5f239745d643/skills/productivity). See [LICENSE](LICENSE).
