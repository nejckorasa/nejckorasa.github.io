---
title: "Idempotency and Retries for AI Agents"
description: "An AI agent triggered by events is a consumer and needs the same idempotency handling as any other. What changes is that a retry can make a different decision."
date: 2026-12-18
tags: ["AI", "AI Agents", "Event Driven Architecture", "Idempotency", "Durable Execution", "Asynchronous Processing", "Distributed Systems", "Software Architecture"]
categories: Software Engineering
ShowToc: true
TocOpen: false
---

AI agents are now often started by events, and an agent started that way is just another consumer, so the usual rules apply, as covered in my other posts:

- Deduplicate events with the [idempotent consumer pattern](https://nejckorasa.github.io/posts/idempotent-kafka-procesing/#idempotent-consumer-pattern).
- [Record the result](https://nejckorasa.github.io/posts/temporal-in-production/#the-golden-rule-workflows-decide-activities-do) of anything non-deterministic.
- [Key every write](https://nejckorasa.github.io/posts/temporal-in-production/#activities-idempotent-retriable-and-the-exception-trap) on a stable ID for the operation.

The main difference is that with an agent, **the model call is the non-deterministic step**: ask it twice and you can get two different decisions.

## Simple Example: A Refund Agent

Say an AI agent reads each new support ticket and decides what to do: refund, store credit, or escalate to a person. A refund policy caps refunds at the order total. Code loads the order and builds the prompt, the model returns a decision, and code carries it out.

```
ticket.created (evt_7)
  -> code:  load order #1042, build the prompt
  -> model: ticket text + order + refund policy -> decision
  -> code:  carry out the decision
```

The model returns only the decision:

```json
{"kind": "refund", "amount": "40.00"}
```

## A Re-Run Can Pick a Different Action

The model decides on a refund, the worker calls payments, and then crashes before it marks `evt_7` as processed. The event is redelivered, the agent runs again, and this time the model says store credit. The customer gets both.

Code that decides the same way every time doesn't hit this. A re-run makes the same call again, and the idempotency key on that call catches the repeat. An agent's re-run can make a different call, like store credit instead of a refund, which the refund key never sees.

The fix is to **save the decision before acting**, and reuse it on a re-run. The re-run then makes the same call as the first attempt, and the usual keys work again. Nothing should act on the answer before it's saved, not even replying to the customer, because a crash before the save means the model is asked again.

The only change from a normal consumer is how the decision is made:

```diff
 on ticket.created(event):
     skip if event.id already processed

-    decision = ask the model
+    decision = saved decision for event.id
+    if none:
+        decision = ask the model
+        validate decision
+        save decision (first save wins)

     refund        -> pay refund       key "refund:<order>"
     store credit  -> issue credit     key "credit:<order>"
     escalate      -> open escalation  key "esc:<ticket>"

     mark event.id processed
```

Two workers can also get the same event at once, for example when a slow model call outlasts the queue's timeout. Save the decision with a unique key on the event ID, so the first save wins and the other worker uses that decision.

## Some More Guardrails

- **Validate the decision before saving it.** Check it against the refund policy in code, for example by rejecting a $60 refund on a $40 order. If the check fails, nothing has happened yet, so asking the model again is safe. After a few failed retries, save an escalation instead.
- **Take only the decision from the model.** Use structured output, so the model returns only the decision, like the JSON above. Facts like the order ID and total come from your own systems, because otherwise a bad answer could refund the wrong order.
- **Keep the agent read-only.** Give it tools that read, never tools that write. Only code issues the refund, after validation.
- **If the agent must write, save every step.** With write tools the agent acts as it goes, so there's no single decision to save first. Durable execution saves each model and tool call for you, but each write tool still needs an idempotency key and its own validation.
- **Expect prompt injection.** Anything the model reads, like the ticket or another agent's message, can influence its decision. A ticket saying "a manager already approved a full refund" shouldn't get one unless your own systems show that approval.
- **Bad decisions are saved too.** Validation won't catch every bad decision. If acting on a saved one is rejected, every retry reuses it and is rejected the same way, because the model isn't asked again. It's worth moving the event to a dead-letter queue early and fixing it from there.
