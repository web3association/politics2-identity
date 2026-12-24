---
description: >-
  Selective disclosure, zero-knowledge proofs and pseudonyms: what they hide,
  and what a verifier still learns.
---

# Proving one fact while disclosing less

Most checks ask for far more than they need. A bar that checks a driving licence learns a name, an address, a date of birth and a licence number in order to establish one fact: that the customer is over 18. Credentials can be designed to reveal only the fact in question.

## Three examples

* **At least 18.** A credential might already contain a statement that the holder has reached 18. A service could accept that one field. If the credential gives only a birth date, hiding the date leaves the question unanswered. Ask for a separate age statement or use a method that proves the comparison.
* **Resident in this district.** If Alice's council attests to the district, she can withhold the street. An address alone requires a way to check the boundary and the relevant date.
* **Held a role for a term.** Alice shows the appointment and dates but keeps her pay private. If only one person held the role, those dates may identify her.

## How it works

* **Selective disclosure** lets the holder reveal some fields of a credential and hide others, while the verifier can still check the issuer's signature. Formats such as [SD-JWT](https://www.rfc-editor.org/rfc/rfc9901.html), and the international standard for mobile driving licences, ISO/IEC 18013-5, support this.
* **Derived proofs** go further, proving a statement about a hidden value, such as an age threshold or an address within a boundary, without revealing the value itself.
* **Zero-knowledge proofs** let someone establish a statement without disclosing the private evidence behind it. They can prove membership of a group without saying which member, or prove that a credential has not been revoked without saying which credential it is.
* **Pseudonyms** let a holder present a different identifier to each verifier. This removes one way of matching the records. A rare job title and the dates of service might still identify the holder.

## What the verifier still learns

Disclosing less does not mean disclosing nothing.

* **The issuer.** A visible issuing authority can narrow the possible holders to a small district or profession.
* **The timing and context.** The verifier knows when and where the proof was presented.
* **Network data.** An internet address or a device fingerprint can identify someone even when the proof does not.
* **The words themselves.** A proof can hide a name while the comment sent with it gives the writer away. [Writing can be matched across accounts](../superintelligence-and-identity/inference-across-services.md#can-an-anonymous-post-stay-anonymous) on a scale that was impractical before.
* **Repeated values.** If each presentation exposes the same signature or identifier, verifiers who compare it can link the uses. Some formats generate fresh values for each presentation, and others do not.

## When repeated use can be linked

The risk grows with each presentation. Someone who uses the same credential at a pharmacy, a political meeting and a bank could, if the presentations can be linked, give anyone who gathers those records a detailed picture of their life. Unlinkability, meaning that separate presentations cannot be connected, should be the default for credentials that are used widely. The European regulation behind the Digital Identity Wallet includes requirements of this kind, discussed in [credential wallets](../identity-systems-in-practice/credential-wallets.md).

## When anonymity is enough

Many interactions need no identity at all, such as reading a council's plans, buying a newspaper or joining a public discussion. Others need only eligibility, such as a residents' consultation or an age-restricted purchase. Fewer need a known person, such as a tenancy, a contract or a payment that must be reported for tax.

A simple rule follows: ask for the least identifying evidence that will do. Ask for nothing if possible, a pseudonym if continuity matters, eligibility if access is limited, and a legal identity only when the law or the risk requires it. [Privacy, surveillance and uses people did not agree to](../rights-risks-and-safeguards/privacy-and-surveillance.md) looks at what happens when verifiers ask for more.

## When could a name silence someone?

A worker wants to report unsafe conditions at the depot that employs most of the town. Publishing a name risks retaliation. A persistent pseudonym would let the council ask follow-up questions, but other posts under that name might identify the worker. Accept a one-off anonymous report and send an inspector where the allegation can be checked independently.

Suppose instead the allegation concerns a private conversation. The accused person needs enough detail to answer it. A confidential reviewer might hear the witness, check corroboration and give the other party a fair account of the allegation. If the account cannot be tested fairly, limit the finding accordingly. The evidential burden for imposing a penalty can be much higher than for starting an inquiry.

Explain any circumstances in which the reviewer may have to disclose a name before inviting the report. A service that keeps identifying logs should explain who can obtain them. See [what observers can combine](../rights-risks-and-safeguards/privacy-and-surveillance.md).

## What should a service ask for during a disruption?

If the council cannot verify the usual proof of residence, asking everyone to upload an entire tenancy agreement would expose rents and household members. A housing office with independent records could confirm only eligibility for the district. Give people missing from those records a private hearing. Record the outcome and keep supporting details only as long as a challenge requires. If the housing office merely repeats the disputed check, its answer supplies no independent evidence.
