# Claimcheck

**Proof cards for AI-written code.** A Step Code plugin that turns every factual claim an agent makes into something you can check, then shows it red or green before you merge.

> **Demo video:** _coming by Jan 6, 2027_ — 3-minute walkthrough goes here.

Built for the [StepUp Hackathon 2026](https://platform.stepfun.ai) (Step Code Plugins track).

## The problem

Coding agents state facts constantly — *"no callers break", "this fixes the N+1", "tests pass"*. Most of those claims are never checked. You read a confident summary, skim the diff, and merge. When the claim was wrong, you find out in production.

## What it does

1. **Input:** a finished Step Code session plus the diff it produced.
2. **Step 5** extracts each verifiable claim, classifies it (call-site safety, behaviour change, performance, test coverage, API contract) and plans the cheapest check that would settle it — grep, typecheck, test, or AST diff.
3. **Output:** a proof card attached to the commit or PR. Every claim is red or green, with the evidence that decided it.

Claims the plugin cannot settle are marked *unproven* instead of being quietly trusted.

## Status

Early build. Registration in progress; implementation starts at kickoff.
