---
description: Five models tested on the same five tasks, and how they can be combined.
---

# Identity models compared

Christopher Allen's 2016 essay "The Path to Self-Sovereign Identity" described four stages in the development of online identity: centralised, federated, user-centric and self-sovereign. Community vouching runs alongside all of them. Comparing the five on the same everyday tasks shows where each works and where it fails.

<br>

## The five models

* **Centralised.** One authority issues and keeps the record, such as a civil register or a single website's accounts.
* **Federated.** A provider vouches for a person to many services, such as a platform or government login.
* **User-centric.** People manage how their identity is shared across services, through standards that let them choose a provider and approve what is passed on. OpenID was an early example.
* **Self-sovereign.** People hold credentials from many issuers and present them directly to verifiers, without an intermediary.
* **Community vouching.** People who know someone attest to facts about them.

<br>

## Five tasks

| Task               | Centralised                          | Federated                                        | User-centric                            | Self-sovereign                                     | Community vouching                   |
| ------------------ | ------------------------------------ | ------------------------------------------------ | --------------------------------------- | -------------------------------------------------- | ------------------------------------ |
| Enrol              | At the authority's office or website | Once, with the provider                          | Once, with a chosen provider            | Once with each issuer                              | Through people who know you          |
| Prove one fact     | Often reveals the whole record       | The provider passes on what the service asks for | The person approves what is passed on   | Present only that fact, possibly as a proof        | Depends on what the attesters signed |
| Change provider    | Usually impossible                   | Lose access to linked services                   | Possible in principle, hard in practice | Credentials move with the wallet                   | Attestations stay with the person    |
| Recover access     | Go back to the authority             | The provider's recovery process                  | The provider's recovery process         | Issuers reissue, and social recovery restores keys | Ask attesters to vouch again         |
| Challenge an error | Complain to the authority            | Complain to the provider                         | Complain to the provider                | Ask the issuer to correct and reissue              | Ask the community to review          |

<br>

## Compared on what matters

* **Privacy.** Strongest in self-sovereign designs that present one fact without contacting the issuer, and weakest in federated systems where the provider sees every sign-in.
* **Cost.** Federated logins are cheap for services. Central registers are expensive to build but cheap to reuse. Self-sovereign systems shift some cost to wallets and to issuers' infrastructure. Community vouching costs participants' time.
* **Resilience.** Centralised and federated systems fail all at once when the authority or provider fails. Self-sovereign and vouching systems fail in smaller pieces.
* **Inclusion.** Community vouching reaches people with no documents. Self-sovereign and federated systems exclude people without smartphones unless they keep non-digital routes.

<br>

## Combining models

No country or network needs to choose one model, and the most promising arrangements combine them. A council keeps its register, a centralised record, and issues residency credentials that residents hold themselves. A newcomer with no documents is vouched for by a support worker and two neighbours before receiving the same credential. A resident who prefers can still sign in to council services with a government login.

Europe's digital identity wallets, described in [credential wallets](../identity-systems-in-practice/credential-wallets.md), follow a similar pattern: governments issue core credentials, people hold them in wallets, and other issuers add their own.
