---
description: >-
  Issuers, holders and verifiers followed through one residency credential, and
  what 'self-sovereign' does and does not mean.
---

# What self-sovereign identity is and how it works

Self-sovereign identity describes systems in which people hold credentials about themselves and decide when to present them, rather than relying on an intermediary to vouch for them each time.

## Principles

Christopher Allen's 2016 essay set out ten principles. A person's identity should exist independently of any one issuer, be controlled by the person, give them access to their own data, rely on transparent systems, last over time, move between services, work across systems, be used only with their consent, disclose the minimum needed, and protect their rights when these conflict with the needs of the system.

## What self-sovereign means, and what it does not

It does not mean that people can declare any fact about themselves and have it accepted. A residency credential is only worth something because a council checked the facts behind it. Self-sovereign identity changes who holds the evidence and who sees it used, not who has the authority to establish facts.

It also does not mean that people are on their own. Issuers can still revoke a credential obtained by fraud, and people who lose their keys need ways to recover them.

What it does mean is that the person, not an intermediary, decides when to present a credential and to whom, and that presenting it need not tell the issuer.

## Issuers, holders and verifiers

* **The issuer** checks a fact and signs a credential stating it. Alice's council checks her tenancy agreement and issues a residency credential.
* **The holder** keeps the credential in a wallet, which might be an app on a phone, a card or another secure device. Alice holds hers.
* **The verifier** asks for evidence and checks it. The consultation system asks Alice to prove that she is a resident.

The verifier checks the council's signature using the council's public key, published in a registry the verifier trusts. If the council has revoked the credential, perhaps because Alice has moved away, the verifier can check a revocation list without telling the council which credential it is checking.

This assumes the issuer, its register and the checking method remain trustworthy. If [P = NP undermined that assumption for years](../superintelligence-and-identity/p-versus-np-and-control-of-identity.md), Alice might need evidence she could take to a housing officer and challenge privately. Moving the same credential to a different wallet would leave the problem intact.

## The parts

* **Wallets** store credentials and keys and let the holder present them. A wallet can be an app, a smart card or, for people who need help, an account held by a trusted intermediary.
* **Verifiable credentials** are a standard format for signed claims. The World Wide Web Consortium, the main standards body for the web, published version 2.0 of its Verifiable Credentials Data Model as a Recommendation in 2025.
* **Decentralised identifiers** are identifiers that a person or organisation controls without a central registry, also standardised by the World Wide Web Consortium. Issuers often publish one. A different identifier for each verifier makes it harder to link visits. The same unusual details in two records can still identify the holder, as the [W3C privacy guidance](https://www.w3.org/TR/vc-data-model-2.0/#privacy-considerations) explains.
* **Registries** publish issuers' public keys, their accreditation and their revocation lists. A registry can be run by a government, a professional body or a network, or held on a public ledger.

## Three kinds of issuer

* **Institutions**, such as councils, universities and licensing bodies, issue credentials based on their records.
* **Peers** issue attestations: a colleague confirms that Alice mentored them, or a reviewer confirms that her work met the standard. [Records of work and a reputation that travels](../identity-reputation-and-collateral/records-of-work-and-a-reputation-that-travels.md) looks at these.
* **Automatic sources** issue credentials from verifiable digital records, such as a code repository confirming who made a change, or a network confirming that a payment was made.

## Only as good as the check behind it

A credential is only as trustworthy as whoever checked the facts behind it. A forged tenancy agreement accepted by a careless council produces a perfectly valid residency credential for someone who does not live there. When the checks are reliable, a signature can help reveal changes made after issue. A verifier still has to judge the original claim. The [W3C credential standard, section 1.1](https://www.w3.org/TR/vc-data-model-2.0/) distinguishes checking a credential from deciding whether to rely on the claim. If the usual check itself is in doubt, provide [another way to establish the fact in time](recovery-expiry-revocation-and-correction.md). That is why issuers need to be accountable, as [who governs the identity system?](../rights-risks-and-safeguards/who-governs-the-identity-system.md) discusses, and why verifiers should accept credentials only from issuers whose checks they trust.
