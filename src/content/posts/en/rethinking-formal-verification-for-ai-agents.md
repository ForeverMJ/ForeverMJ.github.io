---
title: "Rethinking Formal Verification for AI Agents"
description: "If an AI agent proposes 10,000 solutions overnight, who checks them? I look at how verification costs shape the search and what I’d build for agents designing software and hardware."
date: 2026-12-30
lang: en
tags: ["AI Agents","Formal Verification","Software Engineering","Hardware Design","Lean 4"]
---

An AI agent comes up with 10,000 solutions to a problem overnight. How long will it take us to figure out which ones work?

At five minutes of expert review per solution, we’d wake up to more than 800 hours of work.

That’s why I think large-scale search with AI agents will pay off first on problems that are **hard to solve but cheap to check**.

Take mathematics. A mathematician can spend years looking for a proof. Once we’ve stated the theorem precisely in a system like [Lean 4](https://lean-lang.org/doc/reference/latest/Tactic-Proofs/), we can have a computer check the formal proof an agent submits. The agent can try a line of reasoning, see where it breaks down and try another. If each check is fast, inexpensive and reliable, we can afford a lot of attempts.

I see a similar opportunity in software and hardware. How much faster could we make a program if we let agents try thousands of rewrites, all with the same observable behavior? How much chip area or power could we save if we let them explore functionally equivalent circuit designs under tight timing constraints?

In both cases, we run up against the same question.

**How much does it cost to check one more candidate?**

## 1. Verification costs set the limits of the search

Say a team of agents produces 100 implementations of the same function every hour. The verifier can check 10.

Now give the agents enough compute to write 1,000 implementations an hour. We still get 10 verdicts an hour. What the extra compute buys us is a longer queue.

There’s another cost to that queue. Agents use feedback from one attempt to decide what to try next. By the time the verifier reports a flaw in the first implementation, the agents may have written dozens more that make exactly the same mistake.

Whenever we talk about giving agents more compute at inference time, I want to know how quickly we can get useful feedback to them. **Can our verification tools keep up with the search we’re paying for?**

## 2. How a gap in the tests can steer the search

Coding agents can draw on decades of investment in compilers, automated tests and continuous integration. They can get feedback on each change as soon as the code compiles and the tests run.

A program can pass every unit and integration test and still contain bugs. What’s easy to miss is how a single gap in a test suite can shape the next few thousand attempts.

Suppose we ask an agent to speed up a function. In each round, we take the fastest implementation that passes the tests and use it as the starting point for the next round.

One candidate drops the code that handles an edge case. That makes it the fastest of the bunch. The tests happen to miss that case, so the candidate wins. The next round starts with the bug already in place.

The more implementations we try, the more chances we give the search to stumble across a gap in the tests. And if skipping the work improves the benchmark score, our selection rule can reward the mistake.

That’s where I think formal verification has a much bigger role to play in software engineering. Given a precise specification and explicit assumptions, we can prove that a program meets the specification for every input those assumptions allow. In hardware, we can check whether an optimization at the register-transfer level (RTL) preserves a circuit’s behavior.

Getting that assurance takes work. We have to write specifications, construct proofs, run solvers and revisit those proofs as the code changes. If an agent can make a change in seconds and we need hours to prove it correct, verification becomes the bottleneck.

**Make formal verification faster and cheaper, and the agents themselves become more productive.**

## 3. How agents change the economics of verification

A design flaw in a chip can cost a fortune to fix. A bug in flight control software can cost lives. We’ve long been willing to invest in formal verification when **the cost of a single mistake is high**.

Agents give us a second reason to invest. **Even when the stakes are low, the sheer volume of work can make manual review prohibitively expensive.**

Consider an ordinary software module. If an engineer plans to try two implementations, it can be hard to justify spending a day writing a formal specification. If agents are going to try 10,000, that same investment starts to look like a bargain. Meanwhile, a step that takes just one minute of an engineer’s time on every attempt adds up to nearly 167 hours.

That changes what I’d prioritize in a verification tool.

**Reuse the work we’ve already done.** Two candidates may differ by just a few lines. An incremental verifier can track which parts of a proof depend on those lines and reuse the results that still hold. How much work we can safely carry over from one run to the next matters enormously when we run the verifier thousands of times.

**Put each counterexample to work across the whole search.** Suppose the verifier finds an input that triggers an integer overflow in the first of 100 implementations. We can run that input against the other 99 right away, discard any that fail and give the agents a concrete case to handle in the next round.

Researchers in program synthesis already use this idea in [counterexample-guided inductive synthesis (CEGIS)](https://people.csail.mit.edu/asolar/SynthesisCourse2020/Lecture10.htm). The more candidates we can generate, the more mileage we can get out of a single counterexample.

**Automate the steps that still need an expert.** If a specialist has to prove a lemma, supply a loop invariant or tune a solver on every run, the number of attempts we can afford still depends on how much time that specialist has.

I’d invest in automated theorem proving, faster solvers and incremental verification for both software and hardware. When I evaluate a verifier, I want to know how complex a proof it can handle. I also want to know how it performs in the middle of a search.

**How many candidates can agents explore on a fixed budget of time and compute? Of the designs they can prove correct, how well does the best one perform?**

## 4. What would we build if agents were the users?

When we put AI to work on mathematics, we ask how to make it better at using Lean 4. In software and hardware, we ask how to teach agents to use our compilers, solvers and verification tools.

I’d turn that question around. **If we knew from day one that agents would be using our verification tools, what would we build differently?**

An engineer might spend days working out a single design. Future agents may propose thousands in minutes. That’s a very different workload.

If thousands of agents are working on related proofs in parallel, could they share useful lemmas as soon as one agent proves them? If a thousand implementations differ only slightly, could we verify them in a batch?

Could we prove once and for all when a common program transformation preserves behavior? Agents could then combine verified transformations freely, checking at each step that the conditions still hold.

We could go further and rethink the languages themselves. What would a programming language or a hardware description language look like if we designed it to make code easy for agents to generate and easy for machines to verify?

I think the tools we give agents will increasingly determine which problems they can tackle. If the tools we have today can’t support the scale of search we have in mind, we should build new ones.

**The less we spend checking each candidate, the more of the search space agents can explore on the same budget.**

If I were deciding where to invest in infrastructure for AI agents, formal verification would be near the top of my list.
