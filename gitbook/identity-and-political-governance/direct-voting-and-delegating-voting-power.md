---
description: >-
  Voting on some decisions and delegating others, and the safeguards that keep
  delegation accountable.
---

# Direct voting and delegating voting power

Nobody can follow every decision. Delegation lets people vote directly on what they care about and pass the rest to someone they trust. Identity makes delegation safer by showing who holds each mandate and by stopping votes being counted twice.

<br>

## Alice's choices

Alice votes on the park herself, because she walks past the car park every day and has a clear view. Regional transport plans come up several times a year and involve technical trade-offs, so she delegates her transport votes to a neighbour who follows the subject. When a proposal to close her local station comes up, she overrides the delegation and votes directly on that one decision.

<br>

## Ways to delegate

[Governance](https://governance.web3treasuries.org) describes delegation designs for Web3 networks. The same designs work for political decisions:

* **By subject.** Delegate transport to one person and health to another, and keep planning decisions for yourself.
* **Priority-ranked.** Name several delegates in order. If the first does not vote, the vote passes to the second.
* **Percentage-weighted.** Split a vote between delegates, for example 60 per cent to one and 40 per cent to another.
* **Withdrawable.** Take a delegation back at any time, or override it on a single decision by voting directly.

<br>

## What identity adds

* **Verifying a delegate's mandate.** A delegate can prove how many votes they carry on a decision without revealing who delegated to them.
* **Preventing double counting.** If Alice votes directly, her delegated vote on that decision is cancelled. The same code that stops her voting twice also stops her delegate casting her vote, as [counting each person once](../self-sovereign-identity/counting-each-person-once.md) explains.
* **Duration.** A delegation can carry an end date, so it lapses unless renewed. That protects people who forget they gave one.
* **Known, accountable delegates.** A delegate's voting record can be public even when the people delegating to them are not, so voters can judge whether to keep delegating.

<br>

## Concentration and accountability

Delegation tends to concentrate. Studies of LiquidFeedback, a platform Germany's Pirate Party used for delegated voting, found that a small number of super-voters came to hold large shares of the delegated votes. Concentration is not always bad, because trusted experts may earn it, but it needs to be visible and reversible.

Useful safeguards include:

* publishing how many votes each delegate carries;
* capping the share any one delegate may hold;
* delegations that expire and must be renewed;
* easy withdrawal, so that a delegate who loses trust loses votes quickly.

<br>

## Delegation markets and vote buying

If votes can be delegated, they can be sold, and a buyer could pay people to delegate to them. Identity cannot stop someone accepting money, but it can make a sale hard to enforce. If a buyer cannot tell whether a particular person delegated to them, and that person can quietly withdraw the delegation before the vote is counted, paying becomes a gamble. Designs that let people change their vote or delegation in a way others cannot see are discussed in [ballot secrecy, verifiable results and coercion](ballot-secrecy-verifiable-results-and-coercion.md).

<br>

## Advice and formal permission

A service permitted to explain choices may have no authority to vote. Set the deadline for [withdrawing a delegation](../superintelligence-and-identity/agent-authority.md) and show the voter that a change has taken effect without revealing the ballot.
