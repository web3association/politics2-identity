---
description: >-
  What happens between proving eligibility and counting a ballot, and why
  identity is not the same as secure voting.
---

# Ballot secrecy, verifiable results and coercion

Proving eligibility is only the first step of a vote. The ballot must then be cast in secret, counted correctly and protected from anyone trying to pressure or buy it. Identity helps with the first step, and can undermine the others if it is designed carelessly.

## From eligibility to count

Suppose the advisory park consultation includes a secret count of support. Anyone may still submit ideas. For this illustrative design, assume the eligibility checks work and each resident can submit one final choice.

1. **Eligibility.** The registration team checks residence and provides one entitlement for this count. Alice presents a [code for this decision](../self-sovereign-identity/counting-each-person-once.md).
2. **Casting.** She marks a choice privately. In this design the voting device encrypts the choice before submitting it with the code. Alice needs a way to check that it captured what she meant.
3. **Recording.** The system checks that the code is valid and unused, and records the encrypted ballot.
4. **Counting.** Ballots are decrypted and counted in a way that does not reveal which ballot came with which code.
5. **Checking.** Observers check that every counted ballot came from an eligible voter, that none was counted twice and that the total is right.

## Who could connect a choice to a voter?

* **The issuer** knows who holds each credential. If the voting code could be traced back to the credential, the council could learn how Alice voted, so the code must be derived in a way the issuer cannot link.
* **The voting system** sees codes and ballots. If ballots are decrypted alongside their codes, anyone who later learns a code learns the vote. Separating the ballots from their codes before revealing any choices can limit that risk. Check access to intermediate records, order and timing too.
* **The device** Alice uses could be compromised or watched.
* **People in the room.** Remote voting loses the protection of the polling booth, which is intended to let the voter mark a ballot privately.

## Verifiable results

End-to-end verifiability covers a sequence of checks. A voter needs confidence that the intended choice was captured and included. Observers need evidence that the recorded votes produced the announced total. A receipt that proves the choice to a buyer would undermine ballot secrecy. A check that establishes inclusion without revealing the choice still leaves open whether the device recorded the voter's intention.

At a staffed polling station voters can inspect a paper ballot before depositing it in a sealed box. Observers can watch custody, compare the number issued with ballots accounted for and follow a hand count. Records can still be mishandled. Plan for independent observation and a recount. A printout made from the same disputed digital total afterwards gives observers no independent record of voter intent.

Remote voting may let people participate who cannot reach the station. Compare it with accessible premises, mobile provision where authorised and postal voting, which also exposes some people to pressure at home. The [US National Academies' 2018 report](https://www.nationalacademies.org/news/securing-the-vote-new-report) recommended human-readable paper ballots and opposed returning marked ballots online for US elections. [Estonia's 2023 election observers](https://odihr.osce.org/odihr/elections/estonia/551251) reported efficient administration including internet voting and also identified improvements. Administrative success and evidence capable of settling a disputed result answer different questions.

## Coercion and vote buying

A secret ballot makes pressure harder to enforce by denying other people reliable evidence of the choice. Remote and digital voting can weaken this, because a partner, an employer or a buyer can stand over someone as they vote or demand proof of their choice.

Compare what each safeguard can do when someone is watching.

* **Re-voting.** [Estonia](https://www.valimised.ee/en/internet-voting/more-about-i-voting/introduction-i-voting) counts only the last online vote, and a paper ballot at a polling station takes priority over any online vote. A voter pressured once can vote again later in private.
* **Hidden key changes.** Systems such as [MACI](https://maci.pse.dev/), short for minimal anti-collusion infrastructure, let a voter secretly replace the key their votes are signed with, so a buyer cannot tell whether the vote they watched will count.
* **In-person options.** Polling stations stay open for anyone who wants the protection of the booth.

None is perfect. Re-voting only helps if the voter has a private moment before the deadline, and hidden key changes depend on whoever runs the count keeping individual votes private.

## Why identity is not the same as secure voting

A reliable credential can supply evidence of eligibility under the voting rules. On its own it does nothing to keep the ballot secret, the count honest or the voter free from pressure. A referendum system needs all four, and the safeguards for each should be judged separately. Their cost is part of the comparison in [could referendums become cheaper and more frequent?](could-referendums-become-cheaper-and-more-frequent.md)

Check whether an assistance service can [combine timing and eligibility records](../superintelligence-and-identity/inference-across-services.md) to infer a ballot. Offer a private route independent of the assistant.

## What if the eligibility check fails on polling day?

Let a voter who cannot use the usual credential make a claim before voting closes. Under a provisional ballot procedure an officer can record the time of the claim and keep a sealed, unmarked inner envelope containing the ballot inside a labelled outer one. Decide eligibility and priority before separating the envelopes. Mix accepted inner envelopes with enough others before opening any. If only one such ballot is counted separately, the published difference might reveal the choice. A duplicate of the disputed register offers little help if that register itself is in doubt.

Preserve the opportunity to vote while an urgent appeal is heard. Keep the decision about eligibility separate from any record of the choice. If the remaining uncertainty could change the result, use the [rules agreed before the vote](https://governance.politics2.org/voting-and-participation/secret-ballots-verifiable-counts-and-coercion).

## What if the uncertainty exceeds the margin?

Suppose a simple majority poll shows 501 for and 499 against with three timely ballots still awaiting eligibility decisions. If all three are valid votes against, the result becomes 501 to 502. Announcing a winner now could reverse the decision. Complete the review under the rules set in advance without looking at the choices to decide whom to admit.

With only one missing vote the lead cannot be overturned by adding that ballot. Still resolve the claim. An individual may have lost a right, and one complaint may reveal many other unrecorded refusals. An incorrectly counted vote that should switch sides changes the margin by two. Use the right calculation for the problem in dispute.
