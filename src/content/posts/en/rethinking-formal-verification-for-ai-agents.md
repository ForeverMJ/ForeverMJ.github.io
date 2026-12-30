---
title: "Rethinking Formal Verification for AI Agents"
description: "If an agent proposes 10,000 solutions overnight, who checks them? How verification costs limit search, and what I would build for agents working on software and hardware."
date: 2026-12-30
lang: en
tags: ["AI Agents","Formal Verification","Software Engineering","Hardware Design","Lean 4"]
---

Suppose an AI agent comes up with 10,000 possible solutions overnight. How long would it take us to find out which ones are correct?

At five minutes of expert review per solution, a single night’s work would take more than 800 hours to check.

That’s why I expect the first big breakthroughs from agents searching at scale to come on problems that are **hard to solve but cheap to verify**.

Mathematics is a good place to start.

A mathematician might spend years searching for a proof. Once we’ve formalized the theorem precisely, an agent can submit a complete formal proof and a tool like [Lean 4](https://lean-lang.org/doc/reference/latest/Tactic-Proofs/) can check whether it holds.

The agent can keep trying new lines of reasoning, getting feedback and correcting mistakes. As long as checking each attempt is fast, cheap and reliable, we can keep expanding the search.

Software and hardware offer much the same opportunity.

We can ask an agent to rewrite a program so it runs faster while preserving its behavior. We can also let it revise a hardware design over and over, looking for a functionally equivalent implementation that uses less silicon, draws less power or meets tighter timing constraints.

Both tasks raise the same question about our infrastructure.

**Can we afford to verify what agents produce, over and over again?**

## 1. The cost of verification limits how far agents can search

Suppose a group of agents comes up with 100 solutions to the same engineering problem in an hour.

Our verification system can check only 10 of them per hour.

We could give the agents enough compute to generate 1,000 candidates an hour. We’d still finish checking just 10.

At that point, making the agents faster would do very little for the productivity of the system as a whole.

There’s a second cost to slow verification. Agents use the results of one round to decide what to try next. While they wait to learn why an attempt failed, they can burn through a lot of compute repeating the same mistake.

When we talk about giving agents more compute at inference time, we should also ask a question about the other half of the system.

**Can our verification infrastructure keep up with a search at that scale?**

## 2. Why we need formal verification

Coding agents have inherited a mature set of tools from software engineering. Compilers, unit tests, integration tests and continuous integration systems all give them rapid feedback.

Test suites have a familiar limitation. A program can pass every test and still fail on an untested input or in an execution environment the tests never covered.

That limitation matters even more when agents search at scale.

Imagine asking an agent to make a function run as fast as possible. We count any implementation that passes the tests as correct. Tens of thousands of iterations later, we might end up with an exceptionally fast function. It might also have skipped some edge cases that the tests never exercised.

The more candidates we explore, the more chances we have to find a gap in the verifier. Once an incorrect implementation earns a higher score, the search can start favoring variations of that mistake.

This is why I believe formal verification needs to play a much larger role in software engineering.

Given a precise specification and explicit assumptions, we can use mathematical reasoning to prove that a program meets its specification for every input that satisfies those assumptions. In hardware design, we can likewise check whether an optimization preserves the behavior of a register-transfer-level (RTL) design.

Formal verification comes with substantial engineering costs of its own. Someone has to write the specification, construct proofs, run solvers and verify the system again as the code changes.

If an agent can change the code in seconds but it takes us hours to prove that the change is correct, formal verification itself becomes the bottleneck.

**Making formal verification faster and cheaper is a direct way to make agents more productive.**

## 3. Optimizing formal verification for agents

For decades, the need for highly reliable systems has driven much of the investment in formal verification.

A design flaw in a chip can be enormously expensive. A software error in a flight control system can put lives at risk. These stakes can justify spending considerable time and engineering effort on verification.

Agents give us another reason to invest.

Even for an ordinary software module, we might want an agent to try 10,000 implementations to find the fastest one. A verification task we once ran a handful of times may now run tens of thousands of times.

If we can reuse a formal specification across 10,000 attempts, we can spread the upfront cost of writing it across all of them. Conversely, even one minute of an engineer’s time per attempt adds up to nearly 167 hours.

We’ve long been willing to pay for formal verification because **a single mistake can cost too much**.

We may also be willing to pay for it because **there’s simply too much to check every day**.

Once agents join engineers as regular users of verification tools, we need to revisit what we optimize those tools for.

**Incremental verification**

Many of the candidates an agent generates differ in only a few places. Starting each verification run from scratch means doing the same work repeatedly. How effectively we reuse proofs and intermediate results will directly affect the efficiency of the entire search.

**Getting more out of each counterexample**

Suppose an agent generates 100 implementations. The verifier finds an input that triggers an integer overflow in the first one. We can immediately run that input against the other 99, discard the ones with the same defect and give the counterexample to the agent to guide its next attempt.

[Counterexample-guided inductive synthesis (CEGIS)](https://people.csail.mit.edu/asolar/SynthesisCourse2020/Lecture10.htm) already puts this idea to work. As agents get better at generating candidates, the value of each counterexample grows.

**Automating the verification process**

If every run requires a specialist to prove auxiliary lemmas, supply loop invariants or tune the solver, the amount of human attention available will still limit how far we can scale.

I think we should invest much more in formal verification for both software and hardware. We need stronger automated provers, more efficient solving algorithms and better ways to reuse proofs after code changes.

When evaluating verification infrastructure, I’d like to know what kinds of difficult properties it can prove. I’d also like to measure something else.

**With a fixed budget of time and compute, how many candidates can the agents explore, and how good an implementation can they find and prove correct?**

## 4. Inventing new tools for agents

When we talk about using AI to solve mathematical problems, we often ask how to make AI better at using Lean 4. In software and hardware development, we ask how to help AI use the compilers, solvers and verification tools we already have.

We should also ask whether those tools can support what we hope agents will do.

An engineer might spend days working out a new design. Future agents may propose thousands of designs in minutes. That difference alone is reason enough to reconsider how we build verification tools.

**How would we design these tools if we knew from day one that agents would be using them?**

Could a verifier let thousands of agents working in parallel share what they learn in the course of constructing proofs?

Could we verify a whole batch of similar implementations of the same specification together?

Could we prove in advance the conditions under which common program transformations preserve behavior, then let agents explore freely within those guarantees?

Could we even design new programming languages or hardware description languages with both the cost of generating implementations and the cost of verifying them in mind from the outset?

I think all of these questions deserve serious investment.

The tools and infrastructure available to AI will increasingly determine what it can accomplish. If our existing verification tools can’t support the scale of search we have in mind, we should invent new ones for agents.

**Every reduction in the cost of verification gives agents a chance to explore more of the solution space with the same compute budget.**

That’s why I’d put formal verification near the top of the list of foundational technologies worth investing in for the age of AI agents.
