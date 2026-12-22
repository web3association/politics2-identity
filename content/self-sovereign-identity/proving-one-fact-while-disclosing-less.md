---
description: >-
  Selective disclosure, zero-knowledge proofs and pseudonyms: what they hide,
  and what a verifier still learns.
---

# Proving one fact while disclosing less

Most checks ask for far more than they need. A bar that checks a driving licence learns a name, an address, a date of birth and a licence number in order to establish one fact: that the customer is over 18. Credentials can be designed to reveal only the fact in question.

## Three examples

* **Over 18.** A credential containing a date of birth can prove that the holder is over 18 without revealing the date. The verifier learns a yes or no, and that a trusted issuer stands behind it.
* **Resident in this district.** Alice's residency credential contains her address. For the park consultation, she proves that the address lies within the council's area without revealing the street.
* **Held a role for a term.** Alice's role credential names the role, the term and what she was paid. When applying for a new role, she shows the role and term and leaves out the pay.

## How it works

* **Selective disclosure** lets the holder reveal some fields of a credential and hide others, while the verifier can still check the issuer's signature. Formats such as SD-JWT, and the international standard for mobile driving licences, ISO/IEC 18013-5, support this.
* **Derived proofs** go further, proving a statement about a hidden value, such as an age threshold or an address within a boundary, without revealing the value itself.
* **Zero-knowledge proofs** are a family of cryptographic techniques that prove a statement is true without revealing anything else. They can prove membership of a group without saying which member, or prove that a credential has not been revoked without saying which credential it is.
* **Pseudonyms** let a holder present a different identifier to each verifier. This removes one way of matching the records. A rare job title and the dates of service might still identify the holder.

## What the verifier still learns

Disclosing less does not mean disclosing nothing.

* **The issuer.** A proof backed by Alice's council reveals that she lives somewhere in that council's area, which can itself be sensitive in a small district.
* **The timing and context.** The verifier knows when and where the proof was presented.
* **Network data.** An internet address or a device fingerprint can identify someone even when the proof does not.
* **Repeated values.** If a credential carries the same signature or identifier every time it is used, every verifier sees the same value and can link the uses. Some formats generate fresh values for each presentation, and others do not.

## When repeated use can be linked

The risk grows with each presentation. Someone who uses the same credential at a pharmacy, a political meeting and a bank could, if the presentations can be linked, give anyone who gathers those records a detailed picture of their life. Unlinkability, meaning that separate presentations cannot be connected, should be the default for credentials that are used widely. The European regulation behind the Digital Identity Wallet includes requirements of this kind, discussed in [credential wallets](../identity-systems-in-practice/credential-wallets.md).

## When anonymity is enough

Many interactions need no identity at all, such as reading a council's plans, buying a newspaper or joining a public discussion. Others need only eligibility, such as a residents' consultation or an age-restricted purchase. Fewer need a known person, such as a tenancy, a contract or a payment that must be reported for tax.

A simple rule follows: ask for the least identifying evidence that will do. Ask for nothing if possible, a pseudonym if continuity matters, eligibility if access is limited, and a legal identity only when the law or the risk requires it. [Privacy, surveillance and uses people did not agree to](../rights-risks-and-safeguards/privacy-and-surveillance.md) looks at what happens when verifiers ask for more.

## What should a service ask for during a disruption?

If the council cannot verify the usual proof of residence, asking everyone to upload an entire tenancy agreement would expose rents and household members. A housing office with independent records could confirm only eligibility for the district. Give people missing from those records a private hearing. Record the outcome and keep supporting details only as long as a challenge requires. If the housing office merely repeats the disputed check, its answer supplies no independent evidence.
