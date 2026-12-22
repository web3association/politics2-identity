---
description: >-
  What happens between proving eligibility and counting a ballot, and why
  identity is not the same as secure voting.
---

# Ballot secrecy, verifiable results and coercion

Proving eligibility is only the first step of a vote. The ballot must then be cast in secret, counted correctly and protected from anyone trying to pressure or buy it. Identity helps with the first step, and can undermine the others if it is designed carelessly.

## From eligibility to count

Take Alice's advisory park consultation. Assume the eligibility checks still work and the rules allow one submission per resident.

1. **Eligibility.** Alice proves that she is a resident and produces a code unique to her and to the consultation.
2. **Casting.** Her ballot is encrypted and submitted with the code.
3. **Recording.** The system checks that the code is valid and unused, and records the encrypted ballot.
4. **Counting.** Ballots are decrypted and counted in a way that does not reveal which ballot came with which code.
5. **Checking.** Observers check that every counted ballot came from an eligible voter, that none was counted twice and that the total is right.

## Who could connect a choice to a voter?

* **The issuer** knows who holds each credential. If the voting code could be traced back to the credential, the council could learn how Alice voted, so the code must be derived in a way the issuer cannot link.
* **The voting system** sees codes and ballots. If ballots are decrypted alongside their codes, anyone who later learns a code learns the vote. Mixing ballots before decryption, or counting them while still encrypted, breaks that link.
* **The device** Alice uses could be compromised or watched.
* **People in the room.** Remote voting loses the protection of the polling booth, where nobody can watch a voter mark a ballot.

## Verifiable results

Paper ballots are trusted partly because people can watch the count. Digital voting needs another way to show that the result is right. End-to-end verifiable systems let each voter check that their ballot was recorded as cast, and let anyone check that the recorded ballots were counted correctly, without revealing how anyone voted. Independent observers, published audit data and a paper record are all part of making a result trusted.

## Coercion and vote buying

A secret ballot protects voters from pressure because nobody can confirm how they voted. Remote and digital voting can weaken this, because a partner, an employer or a buyer can stand over someone as they vote or demand proof of their choice.

Several designs resist coercion:

* **Re-voting.** [Estonia](https://www.valimised.ee/en/internet-voting/more-about-i-voting/introduction-i-voting) counts only the last online vote, and a paper ballot at a polling station takes priority over any online vote. A voter pressured once can vote again later in private.
* **Hidden key changes.** Systems such as MACI, short for minimal anti-collusion infrastructure, let a voter secretly replace the key their votes are signed with, so a buyer cannot tell whether the vote they watched will count.
* **In-person options.** Polling stations stay open for anyone who wants the protection of the booth.

None is perfect. Re-voting only helps if the voter has a private moment before the deadline, and hidden key changes depend on whoever runs the count keeping individual votes private.

## Why identity is not the same as secure voting

A reliable credential can supply evidence of eligibility under the voting rules. On its own it does nothing to keep the ballot secret, the count honest or the voter free from pressure. A referendum system needs all four, and the safeguards for each should be judged separately. Their cost is part of the comparison in [could referendums become cheaper and more frequent?](could-referendums-become-cheaper-and-more-frequent.md)

Check whether an assistance service can [combine timing and eligibility records](../superintelligence-and-identity/inference-across-services.md) to infer a ballot. Offer a private route independent of the assistant.

## What if the eligibility check fails on polling day?

Let a voter who cannot use the usual credential make a claim before voting closes. An officer can compare independent evidence of residence with the participation record and allow a private ballot once eligibility is settled. A duplicate of the disputed register offers little help if that register itself is in doubt.

Preserve the opportunity to vote while an urgent appeal is heard. Keep the decision about eligibility separate from any record of the choice. If the remaining uncertainty could change the result, use the [rules agreed before the vote](https://governance.politics2.org/voting-and-participation/secret-ballots-verifiable-counts-and-coercion).
