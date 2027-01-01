# EDITHHH — Illustrative workflow

> **Status:** Concept illustration only. This is not a description of a working application or a promise that these capabilities exist today.

## Scenario: prepare for an exam

A student has several topics to revise, limited time, and wants a plan they can return to over multiple study sessions.

### 1. Capture the goal

The student describes the exam date, topics, available study time, and any constraints they want considered.

**Expected output:** a concise restatement of the goal and the assumptions EDITHHH would use. The student can correct anything before planning continues.

### 2. Build an editable plan

EDITHHH proposes a schedule broken into manageable study sessions. Each session has a topic and a clear outcome.

**Expected output:** a plan the student can inspect, reorder, edit, or reject. The system should not silently turn suggestions into commitments.

### 3. Track progress

After a study session, the student marks it complete and can add a note about what was difficult or what needs another pass.

**Expected output:** a visible distinction between completed, pending, and blocked work.

### 4. Resume with context

When the student returns, EDITHHH provides a short continuation brief: the original goal, current plan, completed sessions, open items, and the next suggested step.

**Expected output:** enough context to continue without rereading an entire conversation.

### 5. Keep authority with the student

The initial concept does not assume permission to send messages, alter calendars, purchase materials, or perform other external actions. Any future integration would need a defined permission scope and explicit approval before consequential actions.

## What this workflow is meant to validate

- Can a user turn a broad goal into a plan they actually want to follow?
- Is progress easier to understand than in a long conversation?
- Does the continuation brief reduce the effort of restarting?
- Can users clearly tell what was suggested, approved, and completed?

## What would count as evidence

A prototype should be tested with real users completing the same workflow. Useful measures include whether they can create a usable plan, accurately identify their next step after returning, and explain which actions the system has or has not taken.

Positive feedback alone is not enough to claim product-market fit or a working feature. The workflow should be revised based on observed friction and outcomes.
