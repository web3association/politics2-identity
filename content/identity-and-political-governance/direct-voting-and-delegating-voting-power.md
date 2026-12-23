---
description: >-
  Voting on some decisions and delegating others, and the safeguards that keep
  delegation accountable.
---

# Direct voting and delegating voting power

Following every decision takes time. Delegation lets people vote directly on what they care about and pass the rest to someone they trust. Identity checks help establish who may delegate. The election authority still has to decide which instruction counts when two arrive for the same voter.

## Alice's choices

Alice votes on the park herself, because she walks past the car park every day and has a clear view. Regional transport plans come up several times a year and involve technical trade-offs, so she delegates her transport votes to a neighbour who follows the subject. When a proposal to close her local station comes up, she overrides the delegation and votes directly on that one decision.

## Ways to delegate

[Governance](https://governance.web3treasuries.org) describes delegation designs for Web3 networks. For political decisions, test each design against equal voting power, secrecy and a private right to change course.

* **By subject.** Delegate transport to one person and health to another, and keep planning decisions for yourself.
* **Priority-ranked.** Name several delegates in order. If the first does not vote, the vote passes to the second.
* **Percentage-weighted.** Split a vote between delegates, for example 60 per cent to one and 40 per cent to another.
* **Withdrawable.** Withdraw for future decisions at any time. Override a delegation on a current question by voting directly before the published deadline.

## What identity adds

* **Verifying a delegate's mandate.** Require a way to check each delegate's weight without identifying the people who chose them. A change in a small group's total can reveal who withdrew. Compare delayed or grouped publication with private inspection by independent observers.
* **Preventing double counting.** If Alice votes directly, her own vote must replace the delegate's use of it. A [code unique to the decision](../self-sovereign-identity/counting-each-person-once.md) could identify a duplicate. Separate rules decide which instruction prevails, including if Alice withdrew the delegation at a polling station.
* **Duration.** A delegation can carry an end date, so it lapses unless renewed. That protects people who forget they gave one.
* **Known, accountable delegates.** A delegate's voting record can be public even when the people delegating to them are not, so voters can judge whether to keep delegating.

## What if Alice has two delegates and a replacement credential?

Alice assigns 60% of her transport vote to one delegate and 40% to another. In a rehearsal both delegates have already submitted their choices. Alice loses her wallet, takes her evidence to a polling station and votes directly before the deadline. The rule gives her personal vote priority. An official cancels the first share but the second service is unreachable. Accepting Alice's full ballot as well could now count 1.4 votes. Rejecting it would let a delegate decide after she intervened.

Settle the weights across all routes before counting, without asking Alice to identify her choice. Let her file a challenge privately while there is time to act. A [replacement credential](../self-sovereign-identity/recovery-expiry-revocation-and-correction.md) can establish her entitlement without proving what happened to the two shares.

Compare one delegate per subject and direct voting with the same private assistance. If splitting a vote offers little benefit, keep the simpler rule. If an independent official cannot verify that a direct vote replaces every share in time without revealing the voter, restrict delegation to advice for that decision. A disputed live ballot needs the [remedy set in advance](ballot-secrecy-verifiable-results-and-coercion.md#what-if-the-eligibility-check-fails-on-polling-day).

## Concentration and accountability

A delegate can acquire the power to change many results while seldom using it. [Kling and colleagues' study of LiquidFeedback](https://arxiv.org/abs/1503.07723), used by Germany's Pirate Party, found that some participants held large numbers of delegated votes. They often agreed with the majority. The observed voting pattern tempers the claim that they routinely overruled other members. It leaves open what might happen in a close contest involving the delegates' own interests.

Measure concentration, how often the delegated weights changed the recorded outcome and whether people could withdraw privately before the next vote. Recounting without the weights holds everyone else's choices fixed. In a system without delegation some participants might instead have voted directly.

Several safeguards can limit that power.

* Let observers check the full count and publish weights in a form that keeps each change private.
* Consider a cap. Explain what happens to any excess, and whether a group of nominally separate delegates could act together.
* Require regular renewal.
* Offer [withdrawal by an independent route](../superintelligence-and-identity/agent-authority.md) before the deadline.

## Delegation markets and vote buying

If votes can be delegated, they can be sold, and a buyer could pay people to delegate to them. Identity cannot stop someone accepting money, but it can make a sale hard to enforce. If a buyer cannot tell whether a particular person delegated to them, and that person can quietly withdraw the delegation before the vote is counted, paying becomes a gamble. Designs that let people change their vote or delegation in a way others cannot see are discussed in [ballot secrecy, verifiable results and coercion](ballot-secrecy-verifiable-results-and-coercion.md).

## Advice and formal permission

A service permitted to explain choices may have no authority to vote. Set the deadline for [withdrawing a delegation](../superintelligence-and-identity/agent-authority.md) and show the voter that a change has taken effect without revealing the ballot.
