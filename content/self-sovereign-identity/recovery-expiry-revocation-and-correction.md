---
description: >-
  How to replace a lost or unreliable credential, protect existing rights and
  keep people from being counted twice when many need help at once.
---

# Recovery, expiry, revocation and correction

Credentials change. People lose phones, move house, finish terms of office and find mistakes in their records. A system that handles these well earns trust. One that handles them badly excludes people at the moments they most need help.

## Four situations

| Situation                                             | Who makes the change                               | What happens to the old credential                             | How the holder can challenge it                                |
| ----------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| Alice loses her phone                                 | The council reissues after checking her again      | Revoked, so whoever finds the phone cannot use it              | Ask for an in-person check if the online route fails           |
| Alice moves to another region                         | Her new council issues a new credential            | It expires, or the old council revokes it                      | Show evidence of the moving date if two votes overlap          |
| Alice's year overseeing the cooperative's agents ends | Nobody, because the credential states its end date | It still proves she held the role, but no longer grants access | Ask the cooperative to correct the dates if they are wrong     |
| The council records the wrong address                 | The council corrects it and reissues               | Revoked and replaced                                           | Ask for review by someone independent of the original decision |

## Recovering access

If Alice loses the keys to her only wallet, she may lose access to the credentials it holds. She still lives in the same district and needs to be able to vote there.

* **Reissue by the issuer.** Alice proves who she is again, and the council issues a new credential and revokes the old one. This depends on the issuer still holding a record, which is usually true for councils and less often true for one-off attestations.
* **Social recovery.** Alice nominates people, such as friends, family or a trusted organisation, who can together authorise a new key. No single one of them can do it alone.
* **Backups.** Encrypted copies held by Alice herself, or by a service she chooses.
* **Assisted access.** For people who cannot manage keys, a trusted intermediary such as a council office or a charity can hold credentials on their behalf, with clear limits and a record of each use.

## Restoring access without a second entitlement

Recovery creates a risk. If a lost credential can be replaced, a dishonest person could claim to have lost one and end up with two. The answer is to tie entitlements to the person's entry in the register rather than to the credential. Where the underlying register and checks remain reliable, require Alice's replacement to preserve her participation status for each purpose, as described in [counting each person once](counting-each-person-once.md). If the consultation allows only one submission, replacing her credential must give her no second submission. If the rules permit [a later vote to replace an earlier one](../identity-and-political-governance/ballot-secrecy-verifiable-results-and-coercion.md), preserve that right too. Check that the earlier vote or [delegated shares](../identity-and-political-governance/direct-voting-and-delegating-voting-power.md#what-if-alice-has-two-delegates-and-a-replacement-credential) no longer count.

## Expiry and revocation

* **Expiry** suits facts that change predictably, such as a term of office, a period of residence or an age band. A credential that states its end date needs no further action.
* **Revocation** suits facts that change unpredictably, such as a credential issued in error, a stolen key or a withdrawn licence. Verifiers check a published revocation list, ideally in a way that does not tell the issuer which credential they are checking.

Expiry is gentler, because the holder knows in advance. Revocation needs safeguards: notice to the holder, reasons, and a way to challenge a revocation that was itself a mistake.

## When losing a credential would cost a right

Some losses matter more than others. Losing a library card is an inconvenience. Losing a residency credential the day before a vote, or the credential needed to collect a monthly benefit payment, can cost someone a right they cannot get back. For those cases:

* **Offline and assisted routes** must stay open, such as voting in person after a check against the register.
* **Reissue times** should be shorter than the deadlines for the decisions that depend on them.
* **Temporary credentials** can be issued on the spot after an in-person check, valid for a short time.

[Exclusion, fraud and coercion in practice](../rights-risks-and-safeguards/exclusion-fraud-and-coercion-in-practice.md) follows these situations through for four people.

Recovering a credential should allow the holder to inspect and suspend [permissions already issued](../superintelligence-and-identity/agent-authority.md). Record the effective time of withdrawal and distinguish outstanding commitments from new ones.

## What if thousands of people need replacements together?

When one phone is lost the issuer can usually rely on its other records. When an entire class of credentials is suspended, check which records and alternative routes remain independent. A backup of the disputed credential may reproduce exactly the same uncertainty.

Take a council with 600 affected residents and three days before a vote. At 100 assisted checks a day it can see 300 people. If all 600 need that route, half will miss the deadline. If 400 can use a separate service, the 200 remaining fit only if appointments are accessible and disputes can be resolved in time. Count residents who cannot travel or who lack the documents usually requested.

Accept provisional claims through a staffed office or outreach team. Use other evidence of residence and provide an appeal outside the issuing office. Check whether an earlier vote or payment was already accepted without recording how anyone voted. If the participation record itself is unreliable, refer the affected decision to its independent authority under the published rules. Reissuing a card alone cannot establish whether a person already voted.

[Estonia's experience](../identity-systems-in-practice/estonia-and-india.md) illustrates why a suspended digital certificate need not end the usefulness of a physical document. Rehearse the harder case too, where both routes depend on the same disputed register.
