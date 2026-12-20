---
description: >-
  What a wallet signature proves, why one person may hold many wallets, and what
  makes an identity hard to fake and hard to take away.
---

# Wallets, pseudonyms and a defensible identity

A wallet is the basic unit of identity on a Web3 network, and it is easy to misunderstand. A wallet signature proves something precise and limited, and most uses of identity need more.

<br>

## What a wallet signature proves

A wallet is a pair of cryptographic keys. Signing a message with the private key proves that whoever signed holds that key at that moment. It does not prove:

* who holds the key;
* that the holder is a person rather than a program;
* that the holder has only one wallet;
* that the key has not been shared, sold or stolen.

<br>

## One person, many wallets

People have good reasons to hold several wallets: one for savings, one for everyday spending, one for each network they use, and some for privacy. Treating each wallet as a separate person is a mistake, and so is assuming that someone with several wallets is cheating. What matters is whether a decision counts people or holdings. A vote weighted by tax paid can add up the contributions of all a person's wallets, so splitting holdings across wallets gains nothing.

<br>

## Returning participants, distinct people and representatives

| Who                          | What needs proving                                | Evidence beyond a signature                                                          |
| ---------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------ |
| A returning participant      | This is the same participant as before            | A role credential, or a record of past signed work linked to a long-lived pseudonym  |
| A unique participant         | This is one person who has not taken part already | A credential from a register the community trusts, and a code unique to this purpose |
| An authorised representative | This wallet may act for an organisation           | A credential from the organisation stating the role, its scope and its term          |

<br>

## A defensible identity

A defensible identity is one that holds up when challenged. In practical terms it is:

* **Hard to impersonate.** Others cannot use it without the holder's keys, and the keys are protected.
* **Hard to take away.** No single platform or issuer can delete it, because credentials from many sources support it.
* **Recoverable.** Losing a device does not mean losing the identity, as [recovery, expiry, revocation and correction](../self-sovereign-identity/recovery-expiry-revocation-and-correction.md) describes.
* **Portable.** It works across networks and services.
* **Able to build a credible history.** Attestations and records accumulate over time.

Non-transferable credentials, sometimes called soulbound tokens on Web3 networks, are one tool. They record facts about a holder that cannot be sold to someone else. They need care, because a public and permanent record can follow someone in ways they did not choose, as [accountability without a social credit system](../identity-reputation-and-collateral/accountability-without-a-social-credit-system.md) discusses.

<br>

## When a network needs evidence behind a pseudonym

A pseudonym is enough for most participation. A network needs more when it is:

* paying someone, where tax law requires a legal identity;
* counting people rather than holdings, where it needs proof of uniqueness;
* giving someone authority over shared funds, where it needs accountability;
* resolving a dispute, where someone may need to be identified to a court.

In each case the evidence should go only to the party that needs it, and the pseudonym can stay public. Private transactions can keep payment details hidden from everyone except those entitled to see them.
