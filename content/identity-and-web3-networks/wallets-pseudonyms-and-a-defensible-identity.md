---
description: >-
  What a wallet signature can establish, why one person may hold many wallets, and what
  makes an identity hard to fake and hard to take away.
---

# Wallets, pseudonyms and a defensible identity

A supplier receives an order signed through Alice's wallet. Has Alice agreed to buy the goods? The supplier needs to know how the wallet is controlled and what she allowed anyone else to do.

## What can a wallet signature establish?

A wallet lets someone manage credentials and approve instructions. In a simple wallet, when the signing and checking methods are reliable, a valid signature is evidence that the corresponding private key was used to sign that message. Alice may sign directly, use a custodian or share control with other people. Several approvals may be required.

Even when the check works, the supplier still needs answers to several questions.

* Who controlled the wallet at the time?
* Did a person or a program act?
* Could the same person be using several wallets?
* Could someone have shared, sold or stolen the key?
* Was this purchase within a [mandate that still applied](../superintelligence-and-identity/agent-authority.md)?

If a whole class of signatures comes into doubt, asking for another signature of the same kind may settle nothing. Allow the holder to [challenge the order and restore access](../self-sovereign-identity/recovery-expiry-revocation-and-correction.md) using independent evidence. A failure to confirm an order also leaves open whether an honest supplier has already acted on it.

## One person, many wallets

People have good reasons to hold several wallets: one for savings, one for everyday spending, one for each network they use, and some for privacy. Treating each wallet as a separate person is a mistake, and so is assuming that someone with several wallets is cheating. What matters is whether a decision counts people or holdings. A vote weighted by tax paid can add up the contributions of all a person's wallets, so dividing the same payment gains nothing if each unit counts once at the same rate. A minimum weight per account changes that result.

## Returning participants, distinct people and representatives

| Who                          | What needs proving                                | Evidence beyond a signature                                                          |
| ---------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------ |
| A returning participant      | This is the same participant as before            | A role credential, or a record of past signed work linked to a long-lived pseudonym  |
| A unique participant         | This is one person who has not taken part already | A credential from a register the community trusts, and a code unique to this purpose |
| An authorised representative | This wallet may act for an organisation           | A credential from the organisation stating the role, its scope and its term          |

## A defensible identity

A defensible identity is one that holds up when challenged. Apply five tests.

* **Hard to impersonate.** Someone who controls one device should still have to establish their authority before taking over the identity or transferring important rights.
* **Hard to take away.** Independent issuers can preserve different parts of a history. Check whether losing a single provider would still make the whole history unusable.
* **Recoverable.** Losing a device does not mean losing the identity, as [recovery, expiry, revocation and correction](../self-sovereign-identity/recovery-expiry-revocation-and-correction.md) describes.
* **Portable.** It works across networks and services.
* **Able to build a credible history.** Attestations and records accumulate over time.

Non-transferable credentials, sometimes called soulbound tokens on Web3 networks, are one tool. The network can restrict transfer of the record between addresses. Whoever controls an address might still lend access, sell control or act for someone else. They need care, because a public and permanent record can follow someone in ways they did not choose, as [accountability without a social credit system](../identity-reputation-and-collateral/accountability-without-a-social-credit-system.md) discusses.

## When a network needs evidence behind a pseudonym

A pseudonym is enough for most participation. Ask for further evidence only where the decision requires it.

* When paying someone, establish a legal identity where tax law requires it.
* When counting members, check each entitlement once.
* When granting access to shared funds, specify who answers for the spending.
* When resolving a dispute, someone may need to be identified to a court.

In each case the evidence should go only to the party that needs it, and the pseudonym can stay public. A payment may still identify someone if the amount, date and purpose are distinctive. Check what the parties can [learn by combining records](../self-sovereign-identity/proving-one-fact-while-disclosing-less.md).

## How can a pseudonym survive a change of provider?

A long-standing contributor wants to carry a record of accepted work to a new account. Asking the old platform to announce the connection is simple if it is still cooperative. It also links the two public histories permanently. The contributor could instead present selected project receipts privately to a new client and ask earlier reviewers to confirm continuity.

Those receipts can establish past work while leaving a dispute over control of the old account unresolved. If someone else also claims the pseudonym, suspend disputed powers, hear evidence from both sides and allow unrelated work under a fresh name. Preserve a route to [collect an earlier debt](../identity-reputation-and-collateral/what-travels-between-communities.md) without requiring public disclosure of every account.
