---
description: >-
  A lost phone, a house move, an expired term and a credential issued in error,
  and how each is put right without creating a second entitlement.
---

# Recovery, expiry, revocation and correction

Credentials change. People lose phones, move house, finish terms of office and find mistakes in their records. A system that handles these well earns trust. One that handles them badly excludes people at the moments they most need help.

<br>

## Four situations

| Situation                                             | Who makes the change                               | What happens to the old credential                             | How the holder can challenge it                                |
| ----------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| Alice loses her phone                                 | The council reissues after checking her again      | Revoked, so whoever finds the phone cannot use it              | Ask for an in-person check if the online route fails           |
| Alice moves to another region                         | Her new council issues a new credential            | It expires, or the old council revokes it                      | Show evidence of the moving date if two votes overlap          |
| Alice's year overseeing the cooperative's agents ends | Nobody, because the credential states its end date | It still proves she held the role, but no longer grants access | Ask the cooperative to correct the dates if they are wrong     |
| The council records the wrong address                 | The council corrects it and reissues               | Revoked and replaced                                           | Ask for review by someone independent of the original decision |

<br>

## Recovering access

A credential lives in a wallet protected by keys. If the keys are lost, so is the credential, unless there is a way to recover them.

* **Reissue by the issuer.** Alice proves who she is again, and the council issues a new credential and revokes the old one. This depends on the issuer still holding a record, which is usually true for councils and less often true for one-off attestations.
* **Social recovery.** Alice nominates people, such as friends, family or a trusted organisation, who can together authorise a new key. No single one of them can do it alone.
* **Backups.** Encrypted copies held by Alice herself, or by a service she chooses.
* **Assisted access.** For people who cannot manage keys, a trusted intermediary such as a council office or a charity can hold credentials on their behalf, with clear limits and a record of each use.

<br>

## Restoring access without a second entitlement

Recovery creates a risk. If a lost credential can be replaced, a dishonest person could claim to have lost one and end up with two. The answer is to tie entitlements to the person's entry in the register rather than to the credential. When Alice's replacement is issued, it produces the same codes as the old one for the same purposes, as described in [counting each person once](counting-each-person-once.md). If she has already voted in a consultation, she cannot vote again with the replacement, and the old credential is revoked so it cannot be used either.

<br>

## Expiry and revocation

* **Expiry** suits facts that change predictably, such as a term of office, a period of residence or an age band. A credential that states its end date needs no further action.
* **Revocation** suits facts that change unpredictably, such as a credential issued in error, a stolen key or a withdrawn licence. Verifiers check a published revocation list, ideally in a way that does not tell the issuer which credential they are checking.

Expiry is gentler, because the holder knows in advance. Revocation needs safeguards: notice to the holder, reasons, and a way to challenge a revocation that was itself a mistake.

<br>

## When losing a credential would cost a right

Some losses matter more than others. Losing a library card is an inconvenience. Losing a residency credential the day before a vote, or the credential needed to collect a monthly benefit payment, can cost someone a right they cannot get back. For those cases:

* **Offline and assisted routes** must stay open, such as voting in person after a check against the register.
* **Reissue times** should be shorter than the deadlines for the decisions that depend on them.
* **Temporary credentials** can be issued on the spot after an in-person check, valid for a short time.

[Exclusion, fraud and coercion in practice](../rights-risks-and-safeguards/exclusion-fraud-and-coercion-in-practice.md) follows these situations through for four people.

Recovering a credential should allow the holder to inspect and suspend [permissions already issued](../superintelligence-and-identity/agent-authority.md). Record the effective time of withdrawal and distinguish outstanding commitments from new ones.
